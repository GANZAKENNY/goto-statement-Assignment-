# Individual Assignment III: PL/SQL Records, Collections and GOTO Statements Demonstration

**Name**: Ganza Kenny 
**ID**: 27550
**Course**: Database Development with PL/SQL (INSY 8311)  
**Instructor**: Mr. Eric Maniraguha  

## Assignment Objective
Demonstrate understanding of PL/SQL Records, Collections, and GOTO Statements by solving a realistic restaurant inventory management problem, implementing the solution, and documenting results in a professional GitHub repository.

## 1. Problem Statement
A restaurant inventory management system needs to efficiently track ingredient availability and automatically flag out-of-stock items for immediate reordering. The system should:

- **Store** ingredient information using **records and collections** for efficient in-memory processing
- **Process** the entire inventory to display current stock levels
- **Identify** out-of-stock ingredients using **GOTO statements** for immediate alert handling
- **Generate** a comprehensive inventory report with highlighted critical items
- **Calculate** total inventory value and identify urgent restocking needs

## 2. Solution Design

### 2.1 Record Type Definition
```sql
TYPE ingredient_rec IS RECORD (
    ingredient_id NUMBER,
    ingredient_name VARCHAR2(100),
    category VARCHAR2(50),
    current_stock NUMBER,
    unit VARCHAR2(20),
    reorder_level NUMBER,
    unit_cost NUMBER(8,2)
);
```

**Record Structure**:
- `ingredient_id` → Unique ingredient identifier
- `ingredient_name` → Name of the ingredient
- `category` → Food category (Produce, Dairy, Meat, etc.)
- `current_stock` → Current inventory quantity
- `unit` → Measurement unit (kg, liters, pieces, etc.)
- `reorder_level` → Minimum stock level before reordering
- `unit_cost` → Cost per unit

### 2.2 Collection Type Definition
```sql
TYPE ingredient_table IS TABLE OF ingredient_rec;
inventory ingredient_table := ingredient_table();
```

- `ingredient_table` → Nested table collection of ingredient records
- `inventory` → Main collection variable for inventory storage

### 2.3 Sample Data Population
```sql
inventory.EXTEND(6);

inventory(1).ingredient_id := 1;
inventory(1).ingredient_name := 'Tomatoes';
inventory(1).category := 'Produce';
inventory(1).current_stock := 15;
inventory(1).unit := 'kg';
inventory(1).reorder_level := 10;
inventory(1).unit_cost := 2.50;

inventory(2).ingredient_id := 2;
inventory(2).ingredient_name := 'Chicken Breast';
inventory(2).category := 'Meat';
inventory(2).current_stock := 0;
inventory(2).unit := 'kg';
inventory(2).reorder_level := 5;
inventory(2).unit_cost := 8.75;

inventory(3).ingredient_id := 3;
inventory(3).ingredient_name := 'Milk';
inventory(3).category := 'Dairy';
inventory(3).current_stock := 8;
inventory(3).unit := 'liters';
inventory(3).reorder_level := 5;
inventory(3).unit_cost := 1.20;

inventory(4).ingredient_id := 4;
inventory(4).ingredient_name := 'Flour';
inventory(4).category := 'Baking';
inventory(4).current_stock := 0;
inventory(4).unit := 'kg';
inventory(4).reorder_level := 15;
inventory(4).unit_cost := 1.80;

inventory(5).ingredient_id := 5;
inventory(5).ingredient_name := 'Olive Oil';
inventory(5).category := 'Oils';
inventory(5).current_stock := 3;
inventory(5).unit := 'liters';
inventory(5).reorder_level := 2;
inventory(5).unit_cost := 12.00;

inventory(6).ingredient_id := 6;
inventory(6).ingredient_name := 'Basil';
inventory(6).category := 'Herbs';
inventory(6).current_stock := 0;
inventory(6).unit := 'bunches';
inventory(6).reorder_level := 5;
inventory(6).unit_cost := 1.50;
```

### 2.4 Inventory Processing with GOTO Statements
```sql
DECLARE
    -- Record and Collection Definitions
    TYPE ingredient_rec IS RECORD (
        ingredient_id NUMBER,
        ingredient_name VARCHAR2(100),
        category VARCHAR2(50),
        current_stock NUMBER,
        unit VARCHAR2(20),
        reorder_level NUMBER,
        unit_cost NUMBER(8,2)
    );
    
    TYPE ingredient_table IS TABLE OF ingredient_rec;
    inventory ingredient_table := ingredient_table();
    
    total_value NUMBER := 0;
    out_of_stock_count NUMBER := 0;
    
BEGIN
    -- Initialize inventory data
    inventory.EXTEND(6);
    
    -- Sample data population (as shown above)
    -- ... data initialization code ...
    
    DBMS_OUTPUT.PUT_LINE('=== RESTAURANT INVENTORY STATUS REPORT ===');
    DBMS_OUTPUT.PUT_LINE('==========================================');
    DBMS_OUTPUT.PUT_LINE('');
    
    -- Process inventory collection
    FOR i IN 1..inventory.COUNT LOOP
        -- Calculate item value
        total_value := total_value + (inventory(i).current_stock * inventory(i).unit_cost);
        
        -- Check if item is out of stock
        IF inventory(i).current_stock = 0 THEN
            out_of_stock_count := out_of_stock_count + 1;
            GOTO OUT_OF_STOCK_ALERT;
        END IF;
        
        -- Check if item is below reorder level
        IF inventory(i).current_stock < inventory(i).reorder_level THEN
            GOTO LOW_STOCK_WARNING;
        END IF;
        
        -- Normal stock display
        DBMS_OUTPUT.PUT_LINE('✓ IN STOCK: ' || RPAD(inventory(i).ingredient_name, 20) || 
                           ' | Stock: ' || RPAD(inventory(i).current_stock || ' ' || inventory(i).unit, 12) ||
                           ' | Category: ' || RPAD(inventory(i).category, 10) ||
                           ' | Value: $' || (inventory(i).current_stock * inventory(i).unit_cost));
        CONTINUE;
        
        <<OUT_OF_STOCK_ALERT>>
        DBMS_OUTPUT.PUT_LINE('🚫 URGENT: ' || RPAD(inventory(i).ingredient_name, 20) || 
                           ' | Stock: ' || RPAD('0 ' || inventory(i).unit, 12) ||
                           ' | Category: ' || RPAD(inventory(i).category, 10) ||
                           ' | ACTION: IMMEDIATE REORDER NEEDED!');
        CONTINUE;
        
        <<LOW_STOCK_WARNING>>
        DBMS_OUTPUT.PUT_LINE('⚠️  WARNING: ' || RPAD(inventory(i).ingredient_name, 20) || 
                           ' | Stock: ' || RPAD(inventory(i).current_stock || ' ' || inventory(i).unit, 12) ||
                           ' | Category: ' || RPAD(inventory(i).category, 10) ||
                           ' | Reorder Level: ' || inventory(i).reorder_level ||
                           ' | ACTION: Consider reordering soon');
        CONTINUE;
        
    END LOOP;
    
    -- Summary Report
    DBMS_OUTPUT.PUT_LINE('');
    DBMS_OUTPUT.PUT_LINE('=== INVENTORY SUMMARY ===');
    DBMS_OUTPUT.PUT_LINE('Total Ingredients: ' || inventory.COUNT);
    DBMS_OUTPUT.PUT_LINE('Out of Stock Items: ' || out_of_stock_count);
    DBMS_OUTPUT.PUT_LINE('Total Inventory Value: $' || total_value);
    
    IF out_of_stock_count > 0 THEN
        DBMS_OUTPUT.PUT_LINE('🚨 ALERT: ' || out_of_stock_count || ' items need immediate restocking!');
    ELSE
        DBMS_OUTPUT.PUT_LINE('✅ All items are in stock.');
    END IF;
    
END;
/
```

## 3. Expected Output
```
=== RESTAURANT INVENTORY STATUS REPORT ===
==========================================

✓ IN STOCK: Tomatoes             | Stock: 15 kg       | Category: Produce   | Value: $37.5
🚫 URGENT: Chicken Breast      | Stock: 0 kg        | Category: Meat      | ACTION: IMMEDIATE REORDER NEEDED!
✓ IN STOCK: Milk                 | Stock: 8 liters    | Category: Dairy     | Value: $9.6
🚫 URGENT: Flour               | Stock: 0 kg        | Category: Baking    | ACTION: IMMEDIATE REORDER NEEDED!
⚠️  WARNING: Olive Oil          | Stock: 3 liters    | Category: Oils      | Reorder Level: 2 | ACTION: Consider reordering soon
