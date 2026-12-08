# 🔥 Ꭰꫝʀᴋㅤ✘ㅤVIP Fʀᴇᴇ Fɪʀᴇ Lɪᴋᴇ Aᴘɪ

> **«🟢 OB55 • 🔵 Fast • 🟣 Async • 🟠 Multi-Region»**

━─━────༺༻────━─━

## 🎯 Features

- 🟢 ❤️ **Free Fire Like System**
- 🔵 ⚡ **300 Parallel Requests**
- 🟣 🌍 **Multi-Region Support**
- 🟠 🔐 **Auto Token Management**
- 🔴 🔄 **Auto Refresh**
- 🟡 🗃️ **Like Cache**
- 🟢 🚫 **Dead Token Skip**
- 🔑 **Key Required — Secure API**
- 💯 **ALL Accounts Send Likes** — 400 accounts = 400 likes

━─━────༺༻────━─━

## 🌍 Regions

| Emoji | Region | Code |
|-------|--------|------|
| 🟢 | India | `IND` |
| 🔵 | Brazil | `BR` |
| 🟣 | United States | `US` |
| 🟠 | South America | `SAC` |
| 🔴 | North America | `NA` |
| 🟡 | Bangladesh | `BD` |
| 🟢 | Russia | `RU` |

━─━────༺༻────━─━

## 🔗 API Endpoint

```
https://YOUR-DOMAIN/like?uid={uid}&server_name={region}&key=BABU
```

### 📌 Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| 🟢 `uid` | ✅ Yes | Player UID |
| 🔵 `server_name` | ✅ Yes | Region Code (IND, BD, BR, etc.) |
| 🔑 `key` | ✅ Yes | API Key (default: `BABU`) |

### 📌 Examples

```
# India Server
https://YOUR-DOMAIN/like?uid=6964918507&server_name=IND&key=BABU

# Bangladesh Server
https://YOUR-DOMAIN/like?uid=6964918507&server_name=BD&key=BABU

# Brazil Server
https://YOUR-DOMAIN/like?uid=6964918507&server_name=BR&key=BABU
```

### 📥 Sample Response

```json
{
  "LikesGivenByAPI": 400,
  "LikesafterCommand": 28799,
  "LikesbeforeCommand": 28399,
  "PlayerNickname": "AyanBro",
  "Server": "IND",
  "UID": 6964918507,
  "status": 1,
  "Elapsed sec": 3.21,
  "tokens_used": 400,
  "total_accounts": 400,
  "failed_accounts": 0,
  "remains": "(209/210)",
  "Credit": "🔥 Ayan Bro | @DARK_VIP_CODEING"
}
```

━─━────༺༻────━─━

## 🔑 Key System

Keys are set in `app.py` inside `VALID_KEYS` set:

```python
VALID_KEYS = {
    "BABU",        # Default key
    # "KEY2",      # Add more keys here
    # "MYKEY123",
}
```

Add karo jitne chahiye — sab kaam karenge.

━─━────༺༻────━─━

## ⚙️ Setup

### 1️⃣ Install Dependencies

```bash
pip install flask pycryptodome aiohttp requests protobuf pyjwt urllib3
```

### 2️⃣ Account Files

```
account_ind.txt   →  UID:PASSWORD (one per line)
account_br.txt    →  UID:PASSWORD (one per line)
account_bd.txt    →  UID:PASSWORD (one per line)
account_ru.txt    →  UID:PASSWORD (one per line)
```

**Example account_ind.txt:**
```
123456789:password1
987654321:password2
111222333:password3
```

Jitne accounts dalo, utne sare like jayenge! 400 accounts = 400 likes ✅

### 3️⃣ Proto Files

```
like_pb2.py
like_count_pb2.py
uid_generator_pb2.py
```

### 4️⃣ Run

```bash
python app.py
```

🌐 Server runs on `http://0.0.0.0:5001`

━─━────༺༻────━─━

## 📂 Project Structure

```
├── app.py
├── like_pb2.py
├── like_count_pb2.py
├── uid_generator_pb2.py
├── account_ind.txt
├── account_br.txt
├── account_bd.txt
├── account_ru.txt
├── token_ind.json   (auto-generated)
├── token_br.json    (auto-generated)
├── token_bd.json    (auto-generated)
└── token_ru.json    (auto-generated)
```

━─━────༺༻────━─━

## 📊 Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| 🟢 `/like` | `GET` | Send likes to a player |
| 🔴 `/reset-limit` | `GET` | Reset daily limit (key required) |

━─━────༺༻────━─━

## 👤 Powered By

- 🔥 Ꭰꫝʀᴋㅤ✘ㅤVIP
- 📢 t.me/YOUR_CHANNEL_USERNAME
- 👤 t.me/YOUR_USERNAME

━─━────༺༻────━─━

### 💜 Ꭰꫝʀᴋㅤ✘ㅤVIP • Free Fire Like API
