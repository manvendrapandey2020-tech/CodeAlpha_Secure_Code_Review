# Secure Coding Review Report
**Project Name:** Vulnerability Assessment & Remediation Notes  
---
## 1. SQL Injection (SQLi)

### Vulnerable Implementation
```python
@app.route('/login', methods=['POST'])
def login():
    username = request.form['username']
    password = request.form['password']
    
    # Vulnerable: directly formatting user inputs into the string allows injection
    query = f"SELECT * FROM users WHERE username = '{username}' AND password = '{password}'"
    cursor.execute(query)
    user = cursor.fetchone()
    return "Login Successful" if user else "Invalid Credentials"
