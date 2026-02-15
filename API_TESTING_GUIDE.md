# 🧪 API TESTING GUIDE - نظام ERP

**تاريخ:** 2026-02-12  
**الهدف:** اختبار جميع الـ APIs للتأكد من عملها بشكل صحيح

---

## 🔧 SETUP

### 1. Get Authentication Token
```bash
# Login
POST http://localhost:8000/api/auth/login
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "password"
}

# Response will include verification_id
# Check Telegram for code, then verify:

POST http://localhost:8000/api/auth/verify
Content-Type: application/json

{
  "verification_id": "xxx",
  "code": "123456"
}

# Response:
{
  "token": "YOUR_TOKEN_HERE",
  "user": {...}
}
```

### 2. Set Token for All Requests
```bash
# Add this header to all subsequent requests:
Authorization: Bearer YOUR_TOKEN_HERE
```

---

## 📦 1. INVENTORY MODULE TESTS

### Test 1.1: Get Dashboard
```bash
GET http://localhost:8000/api/inventory/dashboard
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "summary": {
    "total_products": 100,
    "total_inventory_value": 50000,
    "low_stock_count": 5,
    "out_of_stock_count": 2
  },
  "stock_movement_chart": [...],
  "top_moving_products": [...],
  "low_stock_products": [...]
}

# ✅ Pass if: Returns 200 with data
# ❌ Fail if: 500 error or missing data
```

### Test 1.2: Get Products List
```bash
GET http://localhost:8000/api/inventory/products?page=1&per_page=10
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "data": [
    {
      "id": 1,
      "name": "Product A",
      "sku": "SKU-001",
      "current_stock": 100,
      "stock_value": 5000
    }
  ],
  "meta": {
    "current_page": 1,
    "last_page": 10,
    "total": 100
  }
}

# ✅ Pass if: Returns paginated products
# ❌ Fail if: Empty data or error
```

### Test 1.3: Create Product
```bash
POST http://localhost:8000/api/inventory/products
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "name": "Test Product",
  "sku": "TEST-001",
  "type": "storable",
  "cost": 100,
  "price": 150,
  "unit": "pcs",
  "reorder_level": 10
}

# Expected Response:
{
  "id": 101,
  "name": "Test Product",
  "sku": "TEST-001",
  ...
}

# ✅ Pass if: Product created with ID
# ❌ Fail if: Validation error or 500
```

### Test 1.4: Stock Adjustment (In)
```bash
POST http://localhost:8000/api/inventory/products/quick-adjust
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "product_id": 1,
  "adjustment_type": "in",
  "quantity": 50,
  "reason": "Purchase"
}

# Expected Response:
{
  "message": "Stock adjusted successfully"
}

# ✅ Pass if: Stock increased
# ❌ Fail if: Stock not changed
```

### Test 1.5: Get Stock Moves
```bash
GET http://localhost:8000/api/inventory/stock-moves?page=1&type=in
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "data": [
    {
      "id": 1,
      "product_name": "Product A",
      "type": "in",
      "qty": 50,
      "status": "completed"
    }
  ],
  "summary": {
    "total_in": 500,
    "total_out": 200
  }
}

# ✅ Pass if: Returns stock moves
# ❌ Fail if: Empty or error
```

### Test 1.6: Get Valuation
```bash
GET http://localhost:8000/api/inventory/valuation?page=1
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "data": [
    {
      "product_id": 1,
      "name": "Product A",
      "total_qty": 100,
      "total_value": 5000,
      "avg_cost": 50
    }
  ],
  "summary": {
    "total_products": 50,
    "total_qty": 5000,
    "total_value": 250000
  }
}

# ✅ Pass if: Returns valuation data
# ❌ Fail if: Incorrect calculations
```

### Test 1.7: Get Product Layers (FIFO)
```bash
GET http://localhost:8000/api/inventory/valuation/product/1/layers
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "product": {
    "id": 1,
    "name": "Product A"
  },
  "layers": [
    {
      "id": 1,
      "qty": 50,
      "unit_cost": 100,
      "total_value": 5000,
      "date": "2026-01-01"
    }
  ],
  "summary": {
    "total_qty": 100,
    "total_value": 10000,
    "avg_cost": 100
  }
}

# ✅ Pass if: Returns FIFO layers
# ❌ Fail if: Missing layers or wrong calculations
```

---

## 💰 2. SALES MODULE TESTS

### Test 2.1: Get Sales Dashboard
```bash
GET http://localhost:8000/api/sales-module/dashboard
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "summary": {
    "total_revenue": {
      "value": 100000,
      "change": 15.5
    },
    "total_orders": {
      "value": 50,
      "change": 10
    }
  },
  "revenue_chart": {...},
  "top_customers": [...],
  "recent_orders": [...]
}

# ✅ Pass if: Returns dashboard data
# ❌ Fail if: Missing data or error
```

### Test 2.2: Get Customers
```bash
GET http://localhost:8000/api/sales-module/customers
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "customers": [
    {
      "id": 1,
      "name": "Customer A",
      "email": "customer@example.com",
      "orders_count": 10,
      "total_revenue": 50000
    }
  ],
  "total_count": 100,
  "total_revenue": 500000
}

# ✅ Pass if: Returns customers list
# ❌ Fail if: Empty or error
```

### Test 2.3: Create Customer
```bash
POST http://localhost:8000/api/sales-module/customers
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "code": "CUST-001",
  "name": "Test Customer",
  "email": "test@example.com",
  "phone": "+1234567890"
}

# Expected Response:
{
  "id": 101,
  "code": "CUST-001",
  "name": "Test Customer"
}

# ✅ Pass if: Customer created
# ❌ Fail if: Validation error
```

### Test 2.4: Create Sales Order
```bash
POST http://localhost:8000/api/sales-module/orders
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "customer_id": 1,
  "order_date": "2026-02-12",
  "subtotal": 1000,
  "tax_amount": 100,
  "status": "draft"
}

# Expected Response:
{
  "id": 201,
  "order_no": "SO-2026-0001",
  "customer_id": 1,
  "status": "draft",
  "total_amount": 1100
}

# ✅ Pass if: Order created with order_no
# ❌ Fail if: Missing order_no or error
```

### Test 2.5: Confirm Sales Order
```bash
POST http://localhost:8000/api/sales-module/orders/201/confirm
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "message": "Sales Order confirmed. Stock reserved and Journal Entry created.",
  "data": {
    "id": 201,
    "status": "confirmed"
  },
  "status": "success"
}

# ✅ Pass if: 
#   - Order status changed to 'confirmed'
#   - Stock moves created
#   - Journal entry created
# ❌ Fail if: 
#   - Stock not deducted
#   - No journal entry
#   - Status not changed
```

### Test 2.6: Verify Stock Deduction
```bash
# After confirming order, check stock moves
GET http://localhost:8000/api/inventory/stock-moves?reference_type=sales_order&reference_id=201
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "data": [
    {
      "id": 301,
      "type": "out",
      "qty": 10,
      "status": "completed",
      "reference_type": "sales_order",
      "reference_id": 201
    }
  ]
}

# ✅ Pass if: Stock move exists with type='out' and status='completed'
# ❌ Fail if: No stock move or status='pending'
```

### Test 2.7: Verify Journal Entry
```bash
# Check if journal entry was created
# (Requires accounting routes to be registered)
GET http://localhost:8000/api/accounting/journals?reference_type=sales_order&reference_id=201
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "data": [
    {
      "id": 401,
      "reference_type": "sales_order",
      "reference_id": 201,
      "lines": [
        {
          "account_id": 1, // Accounts Receivable
          "debit": 1100,
          "credit": 0
        },
        {
          "account_id": 2, // Revenue
          "debit": 0,
          "credit": 1100
        }
      ]
    }
  ]
}

# ✅ Pass if: Journal entry exists with correct debit/credit
# ❌ Fail if: No journal entry or incorrect amounts
```

---

## 🛒 3. PURCHASING MODULE TESTS

### Test 3.1: Get Purchase Orders
```bash
GET http://localhost:8000/api/procurement/purchase-orders
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "data": [
    {
      "id": 1,
      "po_no": "PO-2026-0001",
      "vendor_name": "Vendor A",
      "status": "draft",
      "total": 5000
    }
  ]
}

# ✅ Pass if: Returns PO list
# ❌ Fail if: Empty or error
```

### Test 3.2: Create Purchase Order
```bash
POST http://localhost:8000/api/procurement/purchase-orders
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "vendor_id": 1,
  "order_date": "2026-02-12",
  "lines": [
    {
      "product_id": 1,
      "qty": 100,
      "unit_price": 50
    }
  ]
}

# Expected Response:
{
  "id": 501,
  "po_no": "PO-2026-0002",
  "status": "draft",
  "total": 5000
}

# ✅ Pass if: PO created with lines
# ❌ Fail if: Lines not created or error
```

### Test 3.3: Confirm Purchase Order
```bash
POST http://localhost:8000/api/procurement/purchase-orders/501/confirm
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "message": "Purchase Order confirmed",
  "data": {
    "id": 501,
    "status": "confirmed"
  }
}

# ✅ Pass if: Status changed to 'confirmed'
# ❌ Fail if: Status not changed
```

### Test 3.4: Receive Goods
```bash
POST http://localhost:8000/api/procurement/purchase-orders/501/receive
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "receipt_date": "2026-02-12",
  "lines": [
    {
      "po_line_id": 1,
      "qty_received": 100
    }
  ]
}

# Expected Response:
{
  "message": "Goods received successfully",
  "data": {
    "receipt_id": 601,
    "stock_moves": [...]
  }
}

# ✅ Pass if: 
#   - Receipt created
#   - Stock moves (IN) created
#   - FIFO layers created
# ❌ Fail if: 
#   - No stock increase
#   - No FIFO layers
```

### Test 3.5: Create Vendor Bill
```bash
POST http://localhost:8000/api/procurement/purchase-orders/501/bill
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "bill_date": "2026-02-12",
  "bill_no": "BILL-001",
  "amount": 5000
}

# Expected Response:
{
  "message": "Vendor Bill created",
  "data": {
    "bill_id": 701,
    "journal_entry_id": 801
  }
}

# ✅ Pass if: 
#   - Bill created
#   - Journal entry created (Debit: Inventory, Credit: AP)
# ❌ Fail if: 
#   - No journal entry
#   - Incorrect accounting
```

---

## 👥 4. CRM TESTS

### Test 4.1: Create Lead
```bash
POST http://localhost:8000/api/sales-module/leads
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "name": "Test Lead",
  "email": "lead@example.com",
  "phone": "+1234567890",
  "source": "web"
}

# Expected Response:
{
  "id": 901,
  "name": "Test Lead",
  "status": "new"
}

# ✅ Pass if: Lead created
# ❌ Fail if: Error
```

### Test 4.2: Create Opportunity
```bash
POST http://localhost:8000/api/sales-module/opportunities
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "name": "Test Opportunity",
  "customer_id": 1,
  "stage": "qualified",
  "expected_amount": 10000,
  "probability": 50,
  "expected_close_date": "2026-03-01"
}

# Expected Response:
{
  "id": 1001,
  "name": "Test Opportunity",
  "weighted_value": 5000
}

# ✅ Pass if: Opportunity created with weighted_value
# ❌ Fail if: Incorrect weighted_value calculation
```

### Test 4.3: Convert Opportunity to Order
```bash
POST http://localhost:8000/api/sales-module/opportunities/1001/convert
Authorization: Bearer YOUR_TOKEN

# Expected Response:
{
  "message": "Opportunity converted successfully",
  "data": {
    "id": 1101,
    "order_no": "SO-2026-0003",
    "status": "draft"
  }
}

# ✅ Pass if: 
#   - Order created from opportunity
#   - Opportunity marked as converted
# ❌ Fail if: 
#   - No order created
#   - Opportunity still open
```

---

## 🔒 5. SECURITY TESTS

### Test 5.1: Access Without Token
```bash
GET http://localhost:8000/api/inventory/products
# NO Authorization header

# Expected Response:
{
  "message": "Token missing"
}
# Status: 401

# ✅ Pass if: Returns 401
# ❌ Fail if: Returns data (SECURITY BREACH!)
```

### Test 5.2: Access With Invalid Token
```bash
GET http://localhost:8000/api/inventory/products
Authorization: Bearer INVALID_TOKEN_HERE

# Expected Response:
{
  "message": "Invalid or expired token"
}
# Status: 401

# ✅ Pass if: Returns 401
# ❌ Fail if: Returns data (SECURITY BREACH!)
```

### Test 5.3: Cross-Tenant Access (CRITICAL!)
```bash
# Login as Tenant 1 user
# Get token1

# Login as Tenant 2 user
# Get token2

# Create product with token1
POST http://localhost:8000/api/inventory/products
Authorization: Bearer TOKEN1
{
  "name": "Tenant 1 Product",
  ...
}
# Response: { "id": 1201 }

# Try to access Tenant 1's product with Tenant 2's token
GET http://localhost:8000/api/inventory/products/1201
Authorization: Bearer TOKEN2

# Expected Response:
{
  "message": "Not found"
}
# Status: 404

# ✅ Pass if: Returns 404 or 403
# ❌ Fail if: Returns product data (CRITICAL SECURITY BREACH!)
```

---

## ⚡ 6. PERFORMANCE TESTS

### Test 6.1: Dashboard Load Time
```bash
# Measure response time
time curl -H "Authorization: Bearer TOKEN" \
  http://localhost:8000/api/inventory/dashboard

# Expected: < 500ms
# ✅ Pass if: Response time < 500ms
# ⚠️ Warning if: 500ms - 1000ms
# ❌ Fail if: > 1000ms
```

### Test 6.2: Products List with 1000+ Records
```bash
GET http://localhost:8000/api/inventory/products?per_page=100
Authorization: Bearer TOKEN

# Expected: < 1000ms
# ✅ Pass if: Response time < 1000ms
# ❌ Fail if: > 2000ms
```

### Test 6.3: Check for N+1 Queries
```bash
# Enable query logging in Laravel
# Check logs after making request

GET http://localhost:8000/api/sales-module/orders
Authorization: Bearer TOKEN

# Check Laravel log for query count
# ✅ Pass if: < 10 queries
# ⚠️ Warning if: 10-20 queries
# ❌ Fail if: > 20 queries (N+1 problem!)
```

---

## 📊 7. DATA INTEGRITY TESTS

### Test 7.1: FIFO Calculation
```bash
# 1. Create product
# 2. Add stock: 100 units @ $10 = $1000
# 3. Add stock: 50 units @ $12 = $600
# 4. Sell 120 units

# Expected FIFO:
# - Consume all 100 @ $10 = $1000
# - Consume 20 @ $12 = $240
# - Total COGS = $1240
# - Remaining: 30 @ $12 = $360

GET http://localhost:8000/api/inventory/valuation/product/XXX/layers

# ✅ Pass if: 
#   - Remaining qty = 30
#   - Remaining value = $360
#   - Avg cost = $12
# ❌ Fail if: Incorrect calculations
```

### Test 7.2: Order Total Calculation
```bash
POST http://localhost:8000/api/sales-module/orders
{
  "customer_id": 1,
  "order_date": "2026-02-12",
  "subtotal": 1000,
  "tax_amount": 100
}

# Expected:
# total_amount = subtotal + tax_amount = 1100

# ✅ Pass if: total_amount = 1100
# ❌ Fail if: Incorrect calculation
```

---

## 📝 TEST RESULTS TEMPLATE

```markdown
# Test Results - 2026-02-12

## Inventory Module
- [ ] Dashboard: ✅ PASS / ❌ FAIL
- [ ] Products List: ✅ PASS / ❌ FAIL
- [ ] Create Product: ✅ PASS / ❌ FAIL
- [ ] Stock Adjustment: ✅ PASS / ❌ FAIL
- [ ] Stock Moves: ✅ PASS / ❌ FAIL
- [ ] Valuation: ✅ PASS / ❌ FAIL
- [ ] FIFO Layers: ✅ PASS / ❌ FAIL

## Sales Module
- [ ] Dashboard: ✅ PASS / ❌ FAIL
- [ ] Customers: ✅ PASS / ❌ FAIL
- [ ] Create Order: ✅ PASS / ❌ FAIL
- [ ] Confirm Order: ✅ PASS / ❌ FAIL
- [ ] Stock Deduction: ✅ PASS / ❌ FAIL
- [ ] Journal Entry: ✅ PASS / ❌ FAIL

## Purchasing Module
- [ ] Purchase Orders: ✅ PASS / ❌ FAIL
- [ ] Create PO: ✅ PASS / ❌ FAIL
- [ ] Confirm PO: ✅ PASS / ❌ FAIL
- [ ] Receive Goods: ✅ PASS / ❌ FAIL
- [ ] Create Bill: ✅ PASS / ❌ FAIL

## Security
- [ ] No Token: ✅ PASS / ❌ FAIL
- [ ] Invalid Token: ✅ PASS / ❌ FAIL
- [ ] Cross-Tenant: ✅ PASS / ❌ FAIL

## Performance
- [ ] Dashboard < 500ms: ✅ PASS / ❌ FAIL
- [ ] Products < 1000ms: ✅ PASS / ❌ FAIL
- [ ] No N+1 Queries: ✅ PASS / ❌ FAIL

## Data Integrity
- [ ] FIFO Calculation: ✅ PASS / ❌ FAIL
- [ ] Order Totals: ✅ PASS / ❌ FAIL

## Overall Score: __/25 (___%)
```

---

**End of Testing Guide**
