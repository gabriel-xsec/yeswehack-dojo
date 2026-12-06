# 🔑 IDOR - Basic IDOR with Hash as User Identifier

**🧭 Challenge URL:** https://dojo-yeswehack.com/challenge/play/8aa1edcd-db73-4ec8-890b-ee76858e195d
**🧩 Category:** [Modules](https://dojo-yeswehack.com/learn/vulnerabilities/idor)
**✍️ Author:** [YesWeHack](https://dojo-yeswehack.com/user/87c37d72-ba15-4ea6-9202-d77b0f3e8e1b)

---

## 🧠 Skills

> **Required:** *Basic PHP reading, MD5 hashing, JSON format*

> **Learned:** *Identifying predictable hashed identifiers, Exploiting an IDOR by forging a user's MD5 hash ID*

---

## 💬 Information

> **Basic IDOR with hash as user identifier**
> Access the `admin` user that has the id `1` from the `users` list presented in the PHP code.

**Code**
```php
<?php
chdir('/tmp');

function makeHashID($username, $id) {
    return md5($username . $id);
}

// Take the hashid from the client
$hashId = urldecode("e00cf25ad42683b3df678c61f42c6bda");

// Get all the logged in users
$users = json_decode(file_get_contents("files.json"), true);

if ( isset($users[$hashId]) == false ) {
    $hashId = makeHashID("guest", count($users));

    $users[$hashId] = [
        "user" => "guest",
        "secret" => "941Mehj2882Ksq2ltqG22u",
        "logged" => true
    ];
}

print_r($users[$hashId]);

?>
```

---

## 📜 Write Up

Let's start by analyzing the code. We can see it is a PHP script designed to return a user's information based on their `hashId`; if the `hashId` is not provided (or not found), it displays the `guest` user's information instead.

From the challenge instructions, we already know that the target username is `admin` and its ID is `1`.

Reading further, we see that to look up a user's details, the script loads a JSON file (`files.json`) where each key corresponds to a user's `hashId`. This means we need to find the `hashId` of the `admin` user.

At the very top of the code, there is a `makeHashID` function that generates a user's `hashId` from their `username` and `id` by returning the MD5 hash of `username` + `id`.

Based on this, we can compute the MD5 hash of `admin1` on our side, which gives us `e00cf25ad42683b3df678c61f42c6bda`.

- **Input:** `e00cf25ad42683b3df678c61f42c6bda`
- **Result:** `FLAG{5a28c8adcf80152f6abdb0ab1c8ba311}`