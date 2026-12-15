# pure-php-pattern Specification

## Purpose

讓既有的 coding style 能用在不依賴框架的 PHP（8.1 以上）專案。本檔補上其它 spec 沒寫到的 style，並說明 Laravel 專屬規範在 pure PHP 的對應寫法。

## 適用範圍

| 既有規範 | 在 pure PHP 的用法 |
|---|---|
| [code-comment-convention](./code-comment-convention/spec.md) | 直接適用 |
| [commit-convention](./commit-convention/spec.md) | 直接適用；模組表依專案調整 |
| [tdd-pattern](./tdd-pattern/spec.md) | 適用 TDD 循環、測試命名、受測主體直接寫在呼叫處；測試類別繼承 `PHPUnit\Framework\TestCase` |
| [app-service-pattern](./app-service-pattern/spec.md) | 適用方法命名、私有方法粒度、null guard、迴圈結構、init/push、Closure 寫法；框架部分依本檔替換 |
| [controller-refactor-pattern](./controller-refactor-pattern/spec.md) | 適用分層與取值原則；框架部分依本檔替換 |

本檔與上述規範衝突時，pure PHP 專案以本檔為準。

### Laravel package

安裝到 Laravel 應用、由 `ServiceProvider` 掛載的套件以原本的 Laravel 規範為主，只參照本檔下列部分，下方的「Laravel 寫法的替換」不適用。

| 本檔內容 | 套件是否適用 |
|---|---|
| 物件變數命名、多重條件抽方法、呼叫引數內不寫分支、固定值的處理、選填篩選、迴圈內不逐筆查詢、協作流程 | 適用 |
| `Service` 基底類別 | 套件需要自己的基底時參考（不依賴主專案的 `App\Services\Service`），`new static()` 改為 `app(static::class)`；PHPMD 啟用 `StaticAccess` 且沒有基底的套件依〈不使用 `::run()` 的套件〉 |
| `ThrowsRules` trait | 套件取不到主專案的 `ExceptionThrower` 時使用 |
| Composer 引入 `illuminate/*`、`Capsule` 啟動 | 不適用，框架已提供 |

### Laravel 寫法的替換

| Laravel | pure PHP |
|---|---|
| `App\Services\Service`（`BoundHandle`） | 本檔的 `Service` 基底類別 |
| `Collection` / `collect()` 鏈 | 相同，以 Composer 引入 `illuminate/collections` |
| `str()` / `Str` | PHP 原生函式 |
| `Arr` | 相同，`illuminate/collections` 已包含 |
| Eloquent | 相同，以 Composer 引入 `illuminate/database` |
| `FormRequest` | 輸入邊界（front controller、CLI 入口）的驗證 |
| `ExceptionThrower` | 本檔的 `ThrowsRules` trait |

專案已透過 Composer 安裝對應套件時，SHALL 優先用套件，不另外自製。

## Requirements

### Requirement: 集合處理使用 Laravel Collection

專案 SHALL 以 Composer 引入 Laravel Collection：

```bash
composer require illuminate/collections
```

陣列與集合處理 SHALL 依 app-service-pattern 的 Collection 寫法：以 `collect()` 鏈表達對應、分組、彙整，不以 `foreach` 累積區域陣列；`$result` 使用 `Illuminate\Support\Collection`。

```php
require __DIR__ . '/vendor/autoload.php';

$totals = collect($rows)
    ->groupBy('user_id')
    ->map(fn (Illuminate\Support\Collection $group) => $group->sum('hours'));
```

---

### Requirement: 資料查詢使用 Eloquent

專案 SHALL 以 Composer 引入 Eloquent：

```bash
composer require illuminate/database
```

入口以 `Capsule` 啟動一次，Service 與 Model 內 SHALL NOT 建立連線。

```php
use Illuminate\Database\Capsule\Manager as Capsule;

$capsule = new Capsule();
$capsule->addConnection($config['database']);
$capsule->setAsGlobal();
$capsule->bootEloquent();
```

查詢依 app-service-pattern 的〈資料查詢與關聯載入〉：有 Model 時用 `Model::query()`，關聯以 `with()` 載入。

- `DB` facade 與 `DB::transaction()` 不可直接使用，交易改用 `$capsule->getConnection()->transaction()` 或 Model 的 `getConnection()->transaction()`

---

### Requirement: Service 入口與屬性注入

業務邏輯 SHALL 放在 Service 類別，以 `Xxx::run([...])` 呼叫。args 的 key 用 snake_case，對應 `handle()` 的 camelCase 參數與同名的 `private` 屬性。

```php
abstract class Service
{
    public static function run(array $args = []): mixed
    {
        $service = new static();
        $dependencies = [];

        foreach ((new ReflectionMethod($service, 'handle'))->getParameters() as $parameter) {
            $name = $parameter->getName();
            $key = strtolower(preg_replace('/(?<!^)[A-Z]/', '_$0', $name));

            if (array_key_exists($key, $args)) {
                $dependencies[$name] = $args[$key];
            } elseif ($parameter->isDefaultValueAvailable()) {
                $dependencies[$name] = $parameter->getDefaultValue();
            } else {
                throw new InvalidArgumentException(static::class . " 缺少參數 {$key}");
            }

            (new ReflectionProperty($service, $name))->setValue($service, $dependencies[$name]);
        }

        return $service->handle(...$dependencies);
    }
}
```

- `handle()` 參數預設必填，例外條件同 app-service-pattern
- 外部依賴（如 API client、repository）同樣由 args 傳入，不在 Service 內讀全域變數

#### Scenario: 不使用 `::run()` 的套件
- **WHEN** 套件沒有 `::run()` 基底，且 PHPMD 啟用 `StaticAccess`（`cleancode` 規則集）
- **THEN** 以建構子注入依賴、`new` 後呼叫 `handle()`，SHALL NOT 為了 `::run()` 新增基底類別或放寬 PHPMD 規則

```php
final class FindEmployeeTarget
{
    public function __construct(private readonly ServerContext $context)
    {
    }

    public function handle(array $arguments): array
    {
        // prepare*／resolve*／build*／render* 步驟
    }
}

$finder = new FindEmployeeTarget($this->context);
$target = $finder->handle($arguments);
```

- 依賴走建構子，每次呼叫的資料走 `handle()` 參數；屬性宣告方式見下一個 Scenario
- 同一物件會重複呼叫時，`handle()` 開頭 SHALL 重置累積用的屬性
- 一支 Service 一個公開動作、方法命名、`handle()` 只放步驟呼叫等其他規範照舊

#### Scenario: 依賴使用 constructor property promotion
app-service-pattern 的〈屬性宣告方式〉規定不使用 promotion，是因為屬性由 `BoundHandle` 依 `handle()` 參數注入。不使用 `::run()` 的套件沒有這個注入流程，依賴由建構子傳入，屬本檔的例外。

- **WHEN** 不使用 `::run()` 的 Service 宣告屬性
- **THEN** 依下表宣告

| 資料 | 宣告方式 |
|---|---|
| 依賴（repository、API client、context） | 建構子 promotion，`private readonly` |
| 每次呼叫的輸入 | `handle()` 參數；多個步驟需要時，在類別頂層宣告 `private` 屬性並於 `handle()` 指派 |
| 過程中的狀態與結果 | 類別頂層宣告 `private` 屬性，不加 `readonly` |

```php
final class FindEmployeeTarget
{
    private string $keyword;
    private array $result;

    public function __construct(private readonly EmployeeRepository $repository)
    {
    }

    public function handle(string $keyword): array
    {
        $this->keyword = $keyword;
        $this->prepareResult();
        // 其餘步驟

        return $this->renderResult();
    }
}
```

- 每次呼叫的輸入 SHALL NOT 放進建構子
- 使用 `::run()` 的 Service 仍依 app-service-pattern，不使用 promotion

---

### Requirement: 輸入取值與預設值留在邊界

`$_GET`、`$_POST`、`$_COOKIE`、`$argv` SHALL 只在入口讀取與驗證，Service 內 SHALL NOT 讀取。

- 可選欄位的預設值由入口提供
- 傳給 `run()` 的值先指派為區域變數，命名對應 `handle()` 參數
- 明確列出 key，不以 `...$input` 展開

```php
$expectDate = $input['expect_date'];
$keyword = $input['keyword'] ?? '';

$rows = Search::run([
    'expect_date' => $expectDate,
    'keyword' => $keyword,
]);
```

---

### Requirement: 物件變數命名

接 `new Xxx()` 的變數，省略類別名前綴後不會被讀成其它意思時，SHALL 用短名；會混淆時保留完整類別名。

```php
$valueRules = new NetaskValueRules();   // 正確
$rules = new NetaskValueRules();        // 錯誤：易被讀成驗證規則陣列
```

- **WHEN** 同一範圍內有第二種 value rules
- **THEN** 使用 `$netaskValueRules`

---

### Requirement: 多重條件抽成語意化方法

`if` 內有 3 個以上條件時，SHALL 抽成 `is*()` / `has*()`，即使只用一次。少於 3 個但語意不明顯者同樣抽出。

```php
// 錯誤
if ($this->record['approved'] && ! $this->record['voided'] && $this->hours > 0) {

// 正確
if ($this->isSettleable()) {
```

方法名稱說明條件代表什麼，不把條件逐一念出。

---

### Requirement: 呼叫引數內不寫分支

`match`、`switch`、三元運算 SHALL NOT 內嵌在呼叫的引數裡，抽成具名的 private method 並先指派為區域變數。

```php
$column = $this->resolveRaTimeColumn();
$this->whereBetween($column, $range);
```

---

### Requirement: 固定值的處理

| 情況 | 寫法 |
|---|---|
| 一組固定選項值 | backed `enum` |
| 看不出意義的值（如 hash、ID），即使只用一次 | `private const` |
| 看得出意義且只用一次（指令名稱、日期、旗標條件） | 直接寫在使用處 |

```php
private const XXX_OPERATION_ID = '526a9ecedf453c1fb293b2a9d837a4a6';

if (($operation['operationId'] ?? '') !== self::XXX_OPERATION_ID) {
```

`XXX` 換成該值代表的業務名稱。測試碼依 tdd-pattern 的「受測主體直接寫在呼叫處」。

---

### Requirement: 選填篩選用 where*IfNeed()

列表或搜尋類 Service SHALL 以 `prepare*Builder()` 建立 `Builder` 屬性，每個選填條件一個 `where*IfNeed()`（空值 early return），再查詢、`renderResult()` 輸出。不另抽只包一行空值比較的 `has*()`。

```php
private function whereKeywordIfNeed(): void
{
    if ($this->keyword === '') {
        return;
    }

    $this->templateBuilder->where('title', 'like', "%{$this->keyword}%");
}
```

使用 `whereRaw()` 等原生片段時，值 SHALL 以參數綁定傳入，SHALL NOT 串接進 SQL 字串。

---

### Requirement: 迴圈內不逐筆查詢

依多筆資料查關聯紀錄時，有 relation 者用 `with()`；無法以 relation 表達時，SHALL 在 `prepare*()` 一次批次查出並依鍵值分組，後續以 `resolve*()` 在記憶體中篩選。

---

### Requirement: 例外檢查用 throwIf

Service 內「條件成立就拋例外」的檢查 SHALL 用 `throwIf('rule')` 搭配 `ruleXxx(): bool`，不手寫 `if` + `throw`。

```php
trait ThrowsRules
{
    protected function throwIf(string $rule): void
    {
        $method = 'rule' . str_replace(' ', '', ucwords($rule));

        if ($this->{$method}()) {
            throw new DomainException(static::class . ": {$rule}");
        }
    }
}
```

```php
$this->throwIf('agent config not found');

protected function ruleAgentConfigNotFound(): bool
{
    return is_null($this->agentConfig);
}
```

呼叫端需要區分例外類型或 HTTP 狀態碼時，依專案需求擴充 trait。

---

### Requirement: 協作流程

- 修改 production code 前 SHALL 先說明要改什麼並取得同意；測試碼與 spec 文件可直接寫
- 每次寫完 production code SHALL 對照本檔與 code-comment-convention 驗證後再回報
- 只跑相關測試檔，完整回歸交給 CI
- 前端 html、js 調整不新增測試
