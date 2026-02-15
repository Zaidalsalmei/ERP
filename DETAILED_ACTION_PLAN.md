# 🎯 خطة العمل التفصيلية - إصلاح وتطوير نظام ERP

**تاريخ الإنشاء:** 2026-02-12  
**المدة المتوقعة:** 4-6 أسابيع  
**الأولوية:** Critical → High → Medium → Low

---

## 🚨 PHASE 1: CRITICAL FIXES (أسبوع 1)
**الهدف:** إصلاح المشاكل الحرجة التي تؤثر على الأمان وسلامة البيانات

### ✅ Task 1.1: Add Foreign Key Constraints
**Priority:** 🔴 P0 - Critical  
**Estimated Time:** 4 hours  
**Impact:** Data Integrity & Referential Integrity

#### Steps:
```bash
# 1. Create migration file
php artisan make:migration add_comprehensive_foreign_keys

# 2. Add FK constraints for all tables
```

#### Migration Content:
```php
// products table
$table->foreign('tenant_id')->references('id')->on('tenants')->onDelete('cascade');

// stock_moves table
$table->foreign('tenant_id')->references('id')->on('tenants')->onDelete('cascade');
$table->foreign('product_id')->references('id')->on('products')->onDelete('restrict');
$table->foreign('user_id')->references('id')->on('users')->onDelete('set null');

// stock_layers table
$table->foreign('tenant_id')->references('id')->on('tenants')->onDelete('cascade');
$table->foreign('product_id')->references('id')->on('products')->onDelete('cascade');
$table->foreign('stock_move_id')->references('id')->on('stock_moves')->onDelete('cascade');

// sales_orders table
$table->foreign('tenant_id')->references('id')->on('tenants')->onDelete('cascade');
$table->foreign('customer_id')->references('id')->on('crm_customers')->onDelete('restrict');

// sales_order_lines table
$table->foreign('sales_order_id')->references('id')->on('sales_orders')->onDelete('cascade');
$table->foreign('product_id')->references('id')->on('products')->onDelete('restrict');

// crm_customers table
$table->foreign('tenant_id')->references('id')->on('tenants')->onDelete('cascade');

// crm_leads table
$table->foreign('tenant_id')->references('id')->on('tenants')->onDelete('cascade');

// crm_opportunities table
$table->foreign('tenant_id')->references('id')->on('tenants')->onDelete('cascade');
$table->foreign('customer_id')->references('id')->on('crm_customers')->onDelete('cascade');

// purchase_orders table
$table->foreign('tenant_id')->references('id')->on('tenants')->onDelete('cascade');
$table->foreign('vendor_id')->references('id')->on('vendors')->onDelete('restrict');

// purchase_order_lines table
$table->foreign('purchase_order_id')->references('id')->on('purchase_orders')->onDelete('cascade');
$table->foreign('product_id')->references('id')->on('products')->onDelete('restrict');

// acct_journal_entries table
$table->foreign('tenant_id')->references('id')->on('tenants')->onDelete('cascade');

// acct_journal_lines table
$table->foreign('journal_entry_id')->references('id')->on('acct_journal_entries')->onDelete('cascade');
$table->foreign('account_id')->references('id')->on('acct_accounts')->onDelete('restrict');
```

#### Testing:
```sql
-- Verify FK constraints
SELECT 
    TABLE_NAME,
    CONSTRAINT_NAME,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM 
    INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE 
    TABLE_SCHEMA = 'erp_platform'
    AND REFERENCED_TABLE_NAME IS NOT NULL
ORDER BY TABLE_NAME;

-- Test cascading delete
BEGIN;
DELETE FROM tenants WHERE id = 999; -- Test tenant
ROLLBACK;
```

---

### ✅ Task 1.2: Create TenantMiddleware
**Priority:** 🔴 P0 - Critical  
**Estimated Time:** 2 hours  
**Impact:** Security - Prevent cross-tenant data access

#### Files to Create:
**File:** `backend/app/Http/Middleware/TenantMiddleware.php`
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class TenantMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $user = auth()->user();
        
        if (!$user) {
            return response()->json(['message' => 'Unauthenticated'], 401);
        }

        if (!$user->tenant_id) {
            return response()->json(['message' => 'User has no tenant'], 403);
        }

        // Set tenant_id in request for easy access
        $request->merge(['tenant_id' => $user->tenant_id]);
        
        // Optional: Set global scope for all models
        // This ensures all queries automatically filter by tenant_id
        \Illuminate\Database\Eloquent\Builder::macro('forTenant', function () use ($user) {
            return $this->where('tenant_id', $user->tenant_id);
        });

        return $next($request);
    }
}
```

#### Register Middleware:
**File:** `backend/app/Http/Kernel.php`
```php
protected $middlewareAliases = [
    // ...
    'tenant' => \App\Http\Middleware\TenantMiddleware::class,
];
```

#### Apply to Routes:
**File:** `backend/routes/api.php`
```php
Route::middleware(['auth:sanctum', 'tenant'])->group(function () {
    // All protected routes here
});
```

#### Testing:
```bash
# Test with different tenant users
curl -H "Authorization: Bearer TENANT_1_TOKEN" http://localhost:8000/api/products
curl -H "Authorization: Bearer TENANT_2_TOKEN" http://localhost:8000/api/products
# Should return different data
```

---

### ✅ Task 1.3: Fix Routes Inconsistency
**Priority:** 🔴 P0 - Critical  
**Estimated Time:** 1 hour  
**Impact:** Frontend errors and confusion

#### Decision:
**Standardize to:** `/api/sales-module/*`

#### Changes Needed:

**Backend:** `routes/api.php`
```php
// Remove duplicate routes
// Keep only /api/sales-module/* routes

// Add missing routes
Route::prefix('sales-module')->group(function () {
    Route::get('/orders/statuses', [SalesModuleController::class, 'orderStatuses']);
    // ... other routes
});
```

**Frontend:** Update API calls
```typescript
// File: frontend/src/features/sales/api.ts
// Change:
return apiFetch<OrdersPageResponse>(`/api/sales/orders?${queryParams.toString()}`, {
// To:
return apiFetch<OrdersPageResponse>(`/api/sales-module/orders?${queryParams.toString()}`, {

// Change:
return apiFetch<OrderStatus[]>('/api/sales/orders/statuses', { method: 'GET' });
// To:
return apiFetch<OrderStatus[]>('/api/sales-module/orders/statuses', { method: 'GET' });
```

---

### ✅ Task 1.4: Add Database Indexes
**Priority:** 🔴 P0 - Critical  
**Estimated Time:** 2 hours  
**Impact:** Performance

#### Migration:
```php
// products table
$table->index('tenant_id');
$table->index('type');
$table->index('is_active');
$table->index(['tenant_id', 'type']);

// stock_moves table
$table->index('tenant_id');
$table->index('product_id');
$table->index('status');
$table->index('type');
$table->index('happened_at');
$table->index(['tenant_id', 'product_id']);
$table->index(['tenant_id', 'status']);

// stock_layers table
$table->index('tenant_id');
$table->index('product_id');
$table->index(['tenant_id', 'product_id']);

// sales_orders table
$table->index('tenant_id');
$table->index('customer_id');
$table->index('status');
$table->index('order_date');
$table->index(['tenant_id', 'status']);

// sales_order_lines table
$table->index('sales_order_id');
$table->index('product_id');

// crm_customers table
$table->index('tenant_id');
$table->index('email');
$table->index('code');

// purchase_orders table
$table->index('tenant_id');
$table->index('vendor_id');
$table->index('status');
```

#### Testing:
```sql
EXPLAIN SELECT * FROM products WHERE tenant_id = 1 AND type = 'storable';
-- Should show "Using index"

SHOW INDEX FROM products;
-- Verify indexes exist
```

---

## 🔥 PHASE 2: HIGH PRIORITY (أسبوع 2-3)
**الهدف:** إكمال الوحدات الأساسية

### ✅ Task 2.1: Complete Purchasing Module
**Priority:** 🔴 P1 - High  
**Estimated Time:** 12 hours

#### Subtasks:

**2.1.1: Create Purchasing Dashboard**
```typescript
// File: frontend/src/features/procurement/DashboardPage.tsx
- Total POs (by status)
- Total Vendors
- Pending Receipts
- Pending Bills
- Monthly Spending Chart
- Top Vendors
- Recent POs
```

**2.1.2: Complete PO → Receipt Flow**
```php
// File: backend/app/Http/Controllers/ProcurementController.php

public function receiveGoods(Request $request, $id)
{
    // 1. Validate PO exists and is confirmed
    // 2. Create PurchaseReceipt
    // 3. Create PurchaseReceiptLines
    // 4. Create Stock Moves (IN) for each line
    // 5. Create FIFO Layers
    // 6. Update PO status to 'received' or 'partially_received'
    // 7. Return receipt data
}
```

**2.1.3: Complete Receipt → Bill Flow**
```php
public function createBill(Request $request, $id)
{
    // 1. Validate PO and Receipt exist
    // 2. Create VendorBill
    // 3. Create Journal Entry:
    //    Debit: Inventory (asset)
    //    Credit: Accounts Payable (liability)
    // 4. Update PO status to 'billed'
    // 5. Return bill data
}
```

**2.1.4: Frontend Pages**
```typescript
// Create:
- ReceiptsPage.tsx
- BillsPage.tsx
- Update PurchaseOrdersPage.tsx with Receive/Bill actions
```

---

### ✅ Task 2.2: Register Accounting Routes
**Priority:** 🔴 P1 - High  
**Estimated Time:** 2 hours

#### File: `backend/routes/api.php`
```php
Route::prefix('accounting')->middleware(['auth:sanctum', 'tenant'])->group(function () {
    // Dashboard
    Route::get('/dashboard', [AccountingDashboardController::class, 'index']);
    
    // Accounts
    Route::get('/accounts', [AccountingAccountController::class, 'index']);
    Route::post('/accounts', [AccountingAccountController::class, 'store']);
    Route::put('/accounts/{id}', [AccountingAccountController::class, 'update']);
    Route::delete('/accounts/{id}', [AccountingAccountController::class, 'destroy']);
    
    // Journal Entries
    Route::get('/journals', [AccountingJournalController::class, 'index']);
    Route::post('/journals', [AccountingJournalController::class, 'store']);
    Route::get('/journals/{id}', [AccountingJournalController::class, 'show']);
    Route::post('/journals/{id}/post', [AccountingJournalController::class, 'post']);
    
    // Ledger
    Route::get('/ledger', [AccountingLedgerController::class, 'index']);
    Route::get('/ledger/account/{id}', [AccountingLedgerController::class, 'accountLedger']);
    
    // Reports
    Route::get('/reports/trial-balance', [AccountingReportsController::class, 'trialBalance']);
    Route::get('/reports/balance-sheet', [AccountingReportsController::class, 'balanceSheet']);
    Route::get('/reports/income-statement', [AccountingReportsController::class, 'incomeStatement']);
});
```

#### Testing:
```bash
php artisan route:list --path=accounting
# Should show all accounting routes
```

---

### ✅ Task 2.3: Implement Permission System
**Priority:** 🔴 P1 - High  
**Estimated Time:** 8 hours

#### 2.3.1: Create PermissionMiddleware
```php
// File: backend/app/Http/Middleware/PermissionMiddleware.php

public function handle(Request $request, Closure $next, $permission)
{
    $user = auth()->user();
    
    if (!$user->hasPermission($permission)) {
        return response()->json(['message' => 'Unauthorized'], 403);
    }
    
    return $next($request);
}
```

#### 2.3.2: Add Permission Check to User Model
```php
// File: backend/app/Models/User.php

public function hasPermission($permission)
{
    return $this->role->permissions->contains('name', $permission);
}
```

#### 2.3.3: Apply to Routes
```php
Route::delete('/products/{id}', [InventoryController::class, 'deleteProduct'])
    ->middleware('permission:inventory.delete');

Route::post('/sales-module/orders/{id}/confirm', [SalesOrderController::class, 'confirm'])
    ->middleware('permission:sales.confirm');
```

#### 2.3.4: Seed Permissions
```php
// database/seeders/PermissionSeeder.php

$permissions = [
    // Inventory
    'inventory.view',
    'inventory.create',
    'inventory.edit',
    'inventory.delete',
    'inventory.adjust',
    
    // Sales
    'sales.view',
    'sales.create',
    'sales.edit',
    'sales.delete',
    'sales.confirm',
    
    // Purchasing
    'purchasing.view',
    'purchasing.create',
    'purchasing.edit',
    'purchasing.delete',
    'purchasing.receive',
    
    // Accounting
    'accounting.view',
    'accounting.create',
    'accounting.edit',
    'accounting.delete',
    'accounting.post',
];
```

---

## ⚡ PHASE 3: MEDIUM PRIORITY (أسبوع 4)
**الهدف:** تحسينات وإكمال الميزات

### ✅ Task 3.1: Add Order Cancellation
**Priority:** 🟡 P2 - Medium  
**Estimated Time:** 4 hours

#### Implementation:
```php
// File: backend/app/Services/Sales/SalesOrderService.php

public function cancelOrder(SalesOrder $order)
{
    DB::beginTransaction();
    try {
        // 1. Validate order can be cancelled
        if ($order->status === 'delivered') {
            throw new \Exception('Cannot cancel delivered order');
        }
        
        // 2. Reverse stock moves
        $stockMoves = StockMove::where('reference_type', 'sales_order')
            ->where('reference_id', $order->id)
            ->where('status', 'completed')
            ->get();
            
        foreach ($stockMoves as $move) {
            // Create reverse move
            $reverseMove = StockMove::create([
                'tenant_id' => $move->tenant_id,
                'product_id' => $move->product_id,
                'type' => $move->type === 'in' ? 'out' : 'in',
                'qty' => $move->qty,
                'unit_cost' => $move->unit_cost,
                'reference_type' => 'sales_order_cancellation',
                'reference_id' => $order->id,
                'status' => 'completed',
                'happened_at' => now(),
            ]);
            
            // Update FIFO layers
            if ($move->type === 'out') {
                // Restore stock
                $this->restoreStockLayers($move);
            }
        }
        
        // 3. Reverse journal entry
        $journalEntry = AcctJournalEntry::where('reference_type', 'sales_order')
            ->where('reference_id', $order->id)
            ->first();
            
        if ($journalEntry) {
            $this->reverseJournalEntry($journalEntry);
        }
        
        // 4. Update order status
        $order->update(['status' => 'cancelled']);
        
        DB::commit();
        return $order;
        
    } catch (\Exception $e) {
        DB::rollBack();
        throw $e;
    }
}
```

---

### ✅ Task 3.2: Fix N+1 Queries
**Priority:** 🟡 P2 - Medium  
**Estimated Time:** 3 hours

#### Files to Update:

**SalesModuleController.php**
```php
// Before:
$orders = SalesOrder::all();

// After:
$orders = SalesOrder::with(['customer', 'lines.product'])->get();
```

**InventoryController.php**
```php
// Before:
$products = Product::all();
foreach ($products as $product) {
    $product->current_stock; // N+1!
}

// After:
$products = Product::withSum('stockLayers as current_stock', 'remaining_qty')->get();
```

---

### ✅ Task 3.3: Centralize Validation Rules
**Priority:** 🟡 P2 - Medium  
**Estimated Time:** 4 hours

#### Create Form Requests:
```php
// backend/app/Http/Requests/StoreProductRequest.php
class StoreProductRequest extends FormRequest
{
    public function rules()
    {
        return [
            'name' => 'required|string|max:255',
            'sku' => 'nullable|string|unique:products,sku',
            'type' => 'required|in:storable,service,consumable',
            'cost' => 'required|numeric|min:0',
            'price' => 'required|numeric|min:0',
            'reorder_level' => 'nullable|integer|min:0',
        ];
    }
}

// Use in controller:
public function storeProduct(StoreProductRequest $request)
{
    $validated = $request->validated();
    // ...
}
```

---

### ✅ Task 3.4: Improve Error Handling
**Priority:** 🟡 P2 - Medium  
**Estimated Time:** 3 hours

#### Create Custom Exception Handler:
```php
// backend/app/Exceptions/Handler.php

public function render($request, Throwable $exception)
{
    if ($exception instanceof ModelNotFoundException) {
        return response()->json([
            'error' => 'Resource not found',
            'message' => $exception->getMessage()
        ], 404);
    }
    
    if ($exception instanceof ValidationException) {
        return response()->json([
            'error' => 'Validation failed',
            'errors' => $exception->errors()
        ], 422);
    }
    
    if ($exception instanceof AuthorizationException) {
        return response()->json([
            'error' => 'Unauthorized',
            'message' => $exception->getMessage()
        ], 403);
    }
    
    // Log unexpected errors
    \Log::error($exception);
    
    return response()->json([
        'error' => 'Server error',
        'message' => config('app.debug') ? $exception->getMessage() : 'An error occurred'
    ], 500);
}
```

---

## 🏭 PHASE 4: MANUFACTURING (أسبوع 5-6)
**الهدف:** بناء وحدة التصنيع

### ✅ Task 4.1: BOM Management
**Priority:** 🟢 P3 - Low  
**Estimated Time:** 8 hours

#### Backend:
```php
// Routes
Route::prefix('mrp')->group(function () {
    Route::get('/boms', [MrpController::class, 'boms']);
    Route::post('/boms', [MrpController::class, 'storeBom']);
    Route::put('/boms/{id}', [MrpController::class, 'updateBom']);
    Route::delete('/boms/{id}', [MrpController::class, 'deleteBom']);
});
```

#### Frontend:
```typescript
// Create:
- frontend/src/features/manufacturing/BomsPage.tsx
- frontend/src/features/manufacturing/BomForm.tsx
- frontend/src/features/manufacturing/api.ts
```

---

### ✅ Task 4.2: Work Orders Frontend
**Priority:** 🟢 P3 - Low  
**Estimated Time:** 12 hours

#### Pages to Create:
```typescript
- DashboardPage.tsx (Manufacturing overview)
- WorkOrdersPage.tsx (List & filters)
- WorkOrderForm.tsx (Create/Edit)
- WorkOrderDetails.tsx (View with consume/produce actions)
```

---

## 📊 PROGRESS TRACKING

### Week 1: Critical Fixes
- [ ] Task 1.1: Foreign Keys (4h)
- [ ] Task 1.2: TenantMiddleware (2h)
- [ ] Task 1.3: Routes Fix (1h)
- [ ] Task 1.4: Indexes (2h)
- [ ] Testing & Verification (3h)
**Total:** 12 hours

### Week 2-3: Complete Modules
- [ ] Task 2.1: Purchasing (12h)
- [ ] Task 2.2: Accounting Routes (2h)
- [ ] Task 2.3: Permissions (8h)
- [ ] Testing & Verification (6h)
**Total:** 28 hours

### Week 4: Enhancements
- [ ] Task 3.1: Order Cancellation (4h)
- [ ] Task 3.2: Fix N+1 (3h)
- [ ] Task 3.3: Validation (4h)
- [ ] Task 3.4: Error Handling (3h)
- [ ] Testing & Verification (4h)
**Total:** 18 hours

### Week 5-6: Manufacturing (Optional)
- [ ] Task 4.1: BOM Management (8h)
- [ ] Task 4.2: Work Orders Frontend (12h)
- [ ] Testing & Verification (6h)
**Total:** 26 hours

---

## 🎯 SUCCESS CRITERIA

### Phase 1 Complete When:
✅ All FK constraints added and tested  
✅ TenantMiddleware prevents cross-tenant access  
✅ No route inconsistencies  
✅ All queries use indexes  
✅ No critical security vulnerabilities

### Phase 2 Complete When:
✅ PO → Receipt → Bill flow works end-to-end  
✅ All accounting routes accessible  
✅ Permission system enforced on all endpoints  
✅ Integration tests pass

### Phase 3 Complete When:
✅ Orders can be cancelled with proper reversals  
✅ No N+1 queries in main endpoints  
✅ Validation consistent across all forms  
✅ Error handling uniform and informative

### Phase 4 Complete When:
✅ BOM CRUD functional  
✅ Work Orders can be created and processed  
✅ Manufacturing dashboard shows real-time data

---

## 📝 NOTES

- Run tests after each task
- Create database backup before migrations
- Document all API changes
- Update Postman collection
- Keep changelog updated

---

**End of Action Plan**
