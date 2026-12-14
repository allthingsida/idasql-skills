# Analysis Cookbook

Extended query patterns and advanced SQL techniques for binary analysis.

---

## Natural Language Query Examples

### Type Analysis

**"Find typedefs that hide pointers (like HANDLE)"**
```sql
SELECT DISTINCT type_name, arg_type, arg_pointee
FROM types_func_args
WHERE arg_kind = 'ptr' AND arg_type NOT LIKE '%*%';
```

**"Functions with struct parameters"**
```sql
SELECT type_name, arg_name, arg_type FROM types_func_args
WHERE arg_index >= 0 AND arg_kind = 'struct';
```

### Combined Queries

**"Integer-returning functions with 3+ args that return specific values"**
```sql
SELECT f.name, f.return_type, f.arg_count, r.return_num
FROM funcs f
JOIN ctree_v_returns r ON r.func_addr = f.addr
WHERE f.return_kind IN ('int','uint','char','uchar','short','ushort','int64','uint64','int8','int128','uint128','bool')
  AND f.arg_count >= 3
  AND r.return_num IS NOT NULL
ORDER BY r.return_num;
```

**"Fastcall functions that return pointers"**
```sql
SELECT name, return_type, arg_count FROM funcs
WHERE calling_conv = 'fastcall' AND return_kind = 'ptr';
```

---

## Extended Common Query Patterns

### Library Code vs the Program's Own (FLIRT)

```sql
-- Apply the runtime signature that fits, then split the function list
INSERT INTO signatures(name) VALUES ('vc32rtf');
SELECT (flags & 4) != 0 AS library, COUNT(*) AS functions FROM funcs GROUP BY library;

-- Largest functions that no signature recognized
SELECT name, size FROM funcs WHERE NOT (flags & 4) ORDER BY size DESC LIMIT 20;
```

### Security: Dangerous Function Calls with Stack Buffers

```sql
SELECT f.name, c.callee_name, printf('0x%X', c.addr) as addr
FROM funcs f
JOIN ctree_v_calls c ON c.func_addr = f.addr
JOIN ctree_call_args a ON a.func_addr = c.func_addr AND a.call_item_id = c.item_id
WHERE c.callee_name IN ('strcpy', 'strcat', 'sprintf', 'gets', 'memcpy')
  AND a.arg_idx = 0 AND a.arg_var_is_stk = 1
ORDER BY f.name;
```

### Find Zero Comparisons (Potential Error Checks)

```sql
SELECT (SELECT name FROM funcs WHERE addr = func_addr) as func, printf('0x%X', addr) as addr
FROM ctree_v_comparisons
WHERE op_name = 'cot_eq' AND rhs_op = 'cot_num' AND rhs_num = 0;
```

### Calls Inside Loops (Performance Hotspots)

```sql
SELECT f.name, l.callee_name, l.loop_op
FROM ctree_v_calls_in_loops l
JOIN funcs f ON f.addr = l.func_addr
ORDER BY f.name;
```

### malloc with Constant Size

```sql
SELECT (SELECT name FROM funcs WHERE addr = c.func_addr) as func, a.arg_num_value as size
FROM ctree_v_calls c
JOIN ctree_call_args a ON a.func_addr = c.func_addr AND a.call_item_id = c.item_id
WHERE c.callee_name LIKE '%malloc%'
  AND a.arg_idx = 0 AND a.arg_op = 'cot_num'
ORDER BY a.arg_num_value DESC;
```

### Largest Structures

```sql
SELECT name, size, alignment
FROM types
WHERE kind = 'struct' AND size > 0
ORDER BY size DESC
LIMIT 10;
```

### Instruction Profile for a Function

```sql
SELECT mnemonic, COUNT(*) as count
FROM instructions
WHERE func_addr = 0x401330
GROUP BY mnemonic
ORDER BY count DESC;
```

### Import Dependency Map

```sql
SELECT f.name as func_name, i.module, COUNT(*) as api_count
FROM funcs f
JOIN disasm_calls dc ON dc.func_addr = f.addr
JOIN imports i ON dc.callee_addr = i.addr
GROUP BY f.addr, i.module
ORDER BY f.name, api_count DESC;
```

### Find Indirect Calls (Potential Virtual Functions/Callbacks)

```sql
SELECT f.name, COUNT(*) as indirect_calls
FROM funcs f
JOIN disasm_calls dc ON dc.func_addr = f.addr
WHERE dc.callee_addr = 0
GROUP BY f.addr
ORDER BY indirect_calls DESC
LIMIT 20;
```

### String Format Audit (printf-style Vulnerabilities)

```sql
SELECT f.name, c.callee_name, printf('0x%X', c.addr) as addr
FROM funcs f
JOIN ctree_v_calls c ON c.func_addr = f.addr
JOIN ctree_call_args a ON a.func_addr = c.func_addr AND a.call_item_id = c.item_id
WHERE c.callee_name LIKE '%printf%'
  AND a.arg_idx = 0
  AND a.arg_op = 'cot_var';
```

### Memory Allocation Patterns

```sql
WITH allocators AS (
    SELECT func_addr, COUNT(*) as alloc_count
    FROM disasm_calls
    WHERE callee_name LIKE '%alloc%' OR callee_name LIKE '%malloc%'
    GROUP BY func_addr
),
freers AS (
    SELECT func_addr, COUNT(*) as free_count
    FROM disasm_calls
    WHERE callee_name LIKE '%free%'
    GROUP BY func_addr
)
SELECT f.name,
       COALESCE(a.alloc_count, 0) as allocations,
       COALESCE(r.free_count, 0) as frees
FROM funcs f
LEFT JOIN allocators a ON f.addr = a.func_addr
LEFT JOIN freers r ON f.addr = r.func_addr
WHERE a.alloc_count > 0 AND COALESCE(r.free_count, 0) = 0
ORDER BY allocations DESC;
```

### Control Flow Anomalies

```sql
SELECT
    f.name,
    f.size,
    COUNT(DISTINCT b.start_addr) as blocks,
    f.size / COUNT(DISTINCT b.start_addr) as avg_block_size
FROM funcs f
JOIN blocks b ON b.func_addr = f.addr
WHERE f.size > 100
GROUP BY f.addr
HAVING COUNT(DISTINCT b.start_addr) > 10
   AND f.size / COUNT(DISTINCT b.start_addr) < 10
ORDER BY blocks DESC;
```

### Return Value Analysis

```sql
SELECT f.name, COUNT(*) as return_count
FROM funcs f
JOIN ctree ct ON ct.func_addr = f.addr
WHERE ct.op_name = 'cit_return'
GROUP BY f.addr
HAVING COUNT(*) > 3
ORDER BY return_count DESC;
```

### Function Signature Queries

```sql
-- Functions returning integers (includes BOOL, DWORD via resolved)
SELECT type_name FROM types_func_args
WHERE arg_index = -1 AND arg_kind IN ('int','uint','char','uchar','short','ushort','int64','uint64','int8','int128','uint128','bool');

-- Functions taking exactly 4 pointer arguments
SELECT type_name, COUNT(*) as ptr_args FROM types_func_args
WHERE arg_index >= 0 AND arg_kind = 'ptr'
GROUP BY type_ordinal HAVING ptr_args = 4;

-- Candidate character-buffer parameters; unsigned-short pointers are not proof of strings
SELECT DISTINCT type_name FROM types_func_args
WHERE arg_index >= 0 AND arg_kind = 'ptr'
  AND arg_ptr_depth = 1 AND arg_pointee_kind IN ('char', 'uchar', 'ushort');

-- Typedefs hiding pointers (HANDLE, HMODULE, etc.)
SELECT DISTINCT type_name, arg_type FROM types_func_args
WHERE arg_kind = 'ptr' AND arg_type NOT LIKE '%*%';

-- Functions returning void pointers
SELECT type_name FROM types_func_args
WHERE arg_index = -1 AND arg_kind = 'ptr' AND arg_pointee_kind = 'void';
```

### Loops with System Calls (Performance/Security Hotspots)

```sql
SELECT
    f.name as function,
    l.callee_name as api_called,
    l.loop_op as loop_type
FROM ctree_v_calls_in_loops l
JOIN funcs f ON f.addr = l.func_addr
JOIN imports i ON l.callee_name = i.name
ORDER BY f.name;
```

### Type Usage Statistics

```sql
SELECT tm.type_name, COUNT(DISTINCT ct.func_addr) as func_count
FROM types_members tm
JOIN ctree ct ON ct.var_name = tm.member_name
GROUP BY tm.type_name
ORDER BY func_count DESC
LIMIT 20;
```

### Data Section Analysis

```sql
SELECT
    f.name,
    s.name as segment,
    COUNT(*) as data_refs
FROM funcs f
JOIN xrefs x ON x.from_func = f.addr
JOIN segments s ON x.to_addr BETWEEN s.start_addr AND s.end_addr
WHERE s.class = 'DATA' AND x.is_code = 0
GROUP BY f.addr, s.name
ORDER BY data_refs DESC
LIMIT 20;
```

### Exception Handler Detection

```sql
-- Functions with multiple chunks (often exception handlers or cold paths).
-- funcs.chunk_count counts every chunk, shared tails included; fchunks.owner
-- names only a tail's primary owner, so grouping fchunks by owner undercounts.
SELECT name, chunk_count, size AS total_size
FROM funcs
WHERE chunk_count > 1
ORDER BY chunk_count DESC;
```

---

## Advanced SQL Patterns

### Common Table Expressions (CTEs)

CTEs make complex queries readable and allow recursive traversal.

#### Basic CTE for Filtering

```sql
-- Find functions that both call malloc AND check return value
WITH malloc_callers AS (
    SELECT DISTINCT func_addr
    FROM disasm_calls
    WHERE callee_name LIKE '%malloc%'
),
null_checkers AS (
    SELECT DISTINCT func_addr
    FROM ctree_v_comparisons
    WHERE rhs_num = 0 AND op_name = 'cot_eq'
)
SELECT f.name
FROM funcs f
JOIN malloc_callers m ON f.addr = m.func_addr
JOIN null_checkers n ON f.addr = n.func_addr;
```

#### CTE with Aggregation

```sql
-- Functions ranked by complexity (calls * blocks)
WITH call_counts AS (
    SELECT func_addr, COUNT(*) as call_cnt
    FROM disasm_calls
    GROUP BY func_addr
),
block_counts AS (
    SELECT func_addr as func_addr, COUNT(*) as block_cnt
    FROM blocks
    GROUP BY func_addr
)
SELECT f.name,
       COALESCE(c.call_cnt, 0) as calls,
       COALESCE(b.block_cnt, 0) as blocks,
       COALESCE(c.call_cnt, 0) * COALESCE(b.block_cnt, 0) as complexity
FROM funcs f
LEFT JOIN call_counts c ON f.addr = c.func_addr
LEFT JOIN block_counts b ON f.addr = b.func_addr
ORDER BY complexity DESC
LIMIT 10;
```

### Recursive CTEs (Call Graph Traversal)

```sql
-- Find all functions reachable from main (up to depth 5)
WITH RECURSIVE call_graph AS (
    SELECT addr as func_addr, name, 0 as depth
    FROM funcs WHERE name = 'main'

    UNION ALL

    SELECT f.addr, f.name, cg.depth + 1
    FROM call_graph cg
    JOIN disasm_calls dc ON dc.func_addr = cg.func_addr
    JOIN funcs f ON f.addr = dc.callee_addr
    WHERE cg.depth < 5
      AND dc.callee_addr != 0
)
SELECT DISTINCT func_addr, name, MIN(depth) as min_depth
FROM call_graph
GROUP BY func_addr
ORDER BY min_depth, name;
```

```sql
-- Reverse call graph: who calls this function (transitive)
WITH RECURSIVE callers AS (
    SELECT DISTINCT dc.func_addr, 1 as depth
    FROM disasm_calls dc
    WHERE dc.callee_addr = 0x401000

    UNION ALL

    SELECT DISTINCT dc.func_addr, c.depth + 1
    FROM callers c
    JOIN disasm_calls dc ON dc.callee_addr = c.func_addr
    WHERE c.depth < 5
)
SELECT (SELECT name FROM funcs WHERE addr = func_addr) as caller, MIN(depth) as distance
FROM callers
GROUP BY func_addr
ORDER BY distance, caller;
```

### Window Functions

```sql
-- Rank functions by size within each segment
SELECT
    s.name as seg,
    f.name,
    f.size,
    ROW_NUMBER() OVER (PARTITION BY s.start_addr ORDER BY f.size DESC) as rank
FROM funcs f
JOIN segments s
  ON f.addr >= s.start_addr
 AND f.addr < s.end_addr
WHERE f.size > 0;
```

```sql
-- Running total of function sizes
SELECT
    name,
    size,
    SUM(size) OVER (ORDER BY addr) as cumulative_size
FROM funcs
ORDER BY addr;
```

```sql
-- Find consecutive functions with similar sizes (possible duplicates)
SELECT
    name,
    size,
    LAG(name) OVER (ORDER BY size) as prev_name,
    LAG(size) OVER (ORDER BY size) as prev_size
FROM funcs
WHERE size > 100;
```

### Complex JOINs

#### Multi-Table Join (Functions with Context)

```sql
SELECT
    f.name,
    f.size,
    s.name as segment,
    (SELECT COUNT(*) FROM blocks WHERE func_addr = f.addr) as block_count,
    (SELECT COUNT(*) FROM disasm_calls WHERE func_addr = f.addr) as outgoing_calls,
    (SELECT COUNT(*) FROM xrefs WHERE to_addr = f.addr AND is_code = 1) as incoming_calls,
    (SELECT COUNT(*) FROM ctree_lvars WHERE func_addr = f.addr) as local_vars
FROM funcs f
JOIN segments s
  ON f.addr >= s.start_addr
 AND f.addr < s.end_addr
ORDER BY f.size DESC
LIMIT 20;
```

#### Self-Join (Compare Functions)

```sql
SELECT
    f1.name as func1,
    f2.name as func2,
    f1.size
FROM funcs f1
JOIN funcs f2 ON f1.size = f2.size AND f1.addr < f2.addr
WHERE f1.size > 50
ORDER BY f1.size DESC;
```

### Subqueries

```sql
-- Functions that call more APIs than average
SELECT f.name, call_count
FROM (
    SELECT func_addr, COUNT(*) as call_count
    FROM disasm_calls dc
    JOIN imports i ON dc.callee_addr = i.addr
    GROUP BY func_addr
) sub
JOIN funcs f ON f.addr = sub.func_addr
WHERE call_count > (
    SELECT AVG(cnt) FROM (
        SELECT COUNT(*) as cnt
        FROM disasm_calls dc
        JOIN imports i ON dc.callee_addr = i.addr
        GROUP BY func_addr
    )
)
ORDER BY call_count DESC;
```

### CASE Expressions

```sql
-- Categorize functions by complexity
SELECT
    name,
    size,
    CASE
        WHEN size < 50 THEN 'tiny'
        WHEN size < 200 THEN 'small'
        WHEN size < 1000 THEN 'medium'
        WHEN size < 5000 THEN 'large'
        ELSE 'huge'
    END as category
FROM funcs
ORDER BY size DESC;
```

```sql
-- Classify strings by content
SELECT
    content,
    CASE
        WHEN content LIKE '%error%' OR content LIKE '%fail%' THEN 'error'
        WHEN content LIKE '%password%' OR content LIKE '%key%' THEN 'sensitive'
        WHEN content LIKE '%http%' OR content LIKE '%://% ' THEN 'url'
        WHEN content LIKE '%.dll%' OR content LIKE '%.exe%' THEN 'file'
        ELSE 'other'
    END as category
FROM strings
WHERE length > 5;
```

### Batch Analysis with UNION ALL

```sql
-- Comprehensive security audit in one query
SELECT 'dangerous_func' as check_type, (SELECT name FROM funcs WHERE addr = func_addr) as location, callee_name as detail
FROM disasm_calls
WHERE callee_name IN ('strcpy', 'strcat', 'sprintf', 'gets', 'scanf')

UNION ALL

SELECT 'crypto_usage', (SELECT name FROM funcs WHERE addr = func_addr), callee_name
FROM disasm_calls
WHERE callee_name LIKE '%Crypt%' OR callee_name LIKE '%AES%' OR callee_name LIKE '%RSA%'

UNION ALL

SELECT 'network_call', (SELECT name FROM funcs WHERE addr = func_addr), callee_name
FROM disasm_calls
WHERE callee_name IN ('socket', 'connect', 'send', 'recv', 'WSAStartup')

UNION ALL

SELECT 'registry_access', (SELECT name FROM funcs WHERE addr = func_addr), callee_name
FROM disasm_calls
WHERE callee_name LIKE 'Reg%'

ORDER BY check_type, location;
```

### Efficient Pagination

```sql
SELECT * FROM (
    SELECT
        f.name,
        f.size,
        ROW_NUMBER() OVER (ORDER BY f.size DESC) as row_num
    FROM funcs f
)
WHERE row_num BETWEEN 101 AND 200;
```

### EXISTS for Efficient Filtering

```sql
-- Functions that have at least one string reference
SELECT f.name
FROM funcs f
WHERE EXISTS (
    SELECT 1 FROM xrefs x
    JOIN strings s ON x.to_addr = s.addr
    WHERE x.from_func = f.addr
);
```

```sql
-- Functions without any calls (leaf functions, EXISTS version)
SELECT f.name, f.size
FROM funcs f
WHERE NOT EXISTS (
    SELECT 1 FROM disasm_calls dc
    WHERE dc.func_addr = f.addr
)
ORDER BY f.size DESC;
```

---

## Graph Table Recipes

### Function complexity dashboard

`func_summary` already combines CFG edges, block counts and call metrics per function:

```sql
SELECT name, size, block_count, edge_count, cyclomatic, call_sites_out, loop_count
FROM func_summary
WHERE size > 32
ORDER BY edge_count DESC
LIMIT 20;
```

### Data references to globals (vulnerability hunting)

Find functions that heavily reference data segments — potential targets for buffer overflow or global state corruption:

```sql
SELECT dr.from_func_name, COUNT(*) as global_refs,
       GROUP_CONCAT(DISTINCT printf('0x%X', dr.to_addr)) as targets
FROM data_refs dr
JOIN segments s ON dr.to_addr BETWEEN s.start_addr AND s.end_addr
WHERE s.class = 'DATA'
GROUP BY dr.from_func_addr
ORDER BY global_refs DESC
LIMIT 20;
```

### Scattered function detection

Functions with low density (code spread across a wide address range) may indicate obfuscation or code injection:

```sql
WITH per_func AS (
    SELECT func_addr,
           MIN(chunk_start) as span_start,
           MAX(chunk_end) as span_end,
           COUNT(*) as chunk_count,
           SUM(block_count) as block_count,
           SUM(total_size) as total_size
    FROM function_chunks
    GROUP BY func_addr
)
SELECT pf.func_addr, (SELECT name FROM names WHERE addr = pf.func_addr LIMIT 1) as func_name,
       pf.chunk_count, pf.block_count, pf.total_size,
       pf.span_end - pf.span_start as address_span,
       CAST(pf.total_size AS REAL) / NULLIF(pf.span_end - pf.span_start, 0) as density
FROM per_func pf
WHERE pf.chunk_count > 1
ORDER BY density ASC
LIMIT 20;
```
