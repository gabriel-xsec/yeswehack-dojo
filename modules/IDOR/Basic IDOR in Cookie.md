# 🍪 IDOR - Basic IDOR in Cookie

**🧭 Challenge URL:** https://dojo-yeswehack.com/challenge/play/53edede7-bf27-478e-8976-e203f778fb4e
**🧩 Category:** [Modules](https://dojo-yeswehack.com/learn/vulnerabilities/idor)
**✍️ Author:** [YesWeHack](https://dojo-yeswehack.com/user/87c37d72-ba15-4ea6-9202-d77b0f3e8e1b)

---

## 🧠 Skills

> **Required:** *Basic Python reading, JSON format, Base64 encoding*

> **Learned:** *Identifying and exploiting a basic IDOR / broken access control in a cookie, Crafting a JSON payload to bypass role verification*

---

## 💬 Information

> **Basic Insecure direct object references (IDOR) in cookie**
> Send JSON data to the application and exploit the poor role verification process to get the flag.
> Can you bypass it ?

**Code**
```python
import json, base64

def adminDashboard(userDataBase64:str):
    userData = {}

    if ( userDataBase64 is not None ):
        try:
            # Make the JSON data into a dictonary:
            userDataJSON = base64.b64decode(userDataBase64)
            userData = json.loads(userDataJSON)
        except:
            return "Invalid user data"

        if userData.get("user") is None or userData.get("role") is None:
            return "Invalid cookie given"

        if userData["role"] is not None and userData["role"] == "admin":
            #Code ...
            return open("flag.txt", "r").read()

    return "Not authorized to access this resource"


jsonInput = ""
print( adminDashboard(jsonInput) )
```

---

## 📜 Write Up

First, we read the server code to understand how it interprets the data we send. We can see it is a Python script with an `adminDashboard` function that takes a string parameter named `userDataBase64`.

Outside the code, we notice that the WAF automatically Base64-encodes our input for us, which is good to know.

Continuing through the code, it Base64-decodes the parameter and parses it as JSON into the `userData` variable. Further down, a first condition checks that two JSON fields are present (`user` and `role`), and the next condition requires `role` to be equal to `"admin"` in order to retrieve the flag.

With all this information in hand, we can directly craft our payload: `{"user":"","role":"admin"}`. We simply include the `user` field (no specific value is needed) and set `role` to `"admin"` to match the condition.

- **Input:** `{"user":"","role":"admin"}`
- **Result:** `FLAG{Id0r_Succ3ssfully_Expl01t3d}`