# Cumulus Console

The cumulus console is easy to use! To get started, open your terminal of choice and try the following:

`$> cumulus run -c`

```bash
INFO[0000] Starting Cumulus node
INFO[0000] Starting listener on 127.0.0.1:8000
INFO[0000] Redirecting logs to logfile
☁️  Welcome to the ☀️  Cumulus console ☁️
>>>
```

Use the `help` command at any time to get more information.

## Getting Started

You will want to make yourself a wallet. You can do so by using the `create` command.

```bash
>>> create
What would you like to create?
 ❯ Wallet
   Transaction
Enter wallet name: my new wallet
💳  New hot wallet created!
🙋  Name: my new wallet
📫  Address: 20b58af1ae1f7640b381a9e62ab9c894dc668685
✊  Emoji Address: 👍 ⚓️ ⚓️ 🍄 ✊ 🙌 🌵 🍄 🍄 🏃 ✋ 🏃 🕑 ⚓️ 🌷 👍 🚁 🌷 🕑 🌷 👏 🙌 🙌 🙌 🍄 🙌 ✋ ✋ 👍 🍄 ✋ 🌷 🤘 ✌️ 🍖 ☝️ 🌵 🍄 👍 🤘
>>>
```

Think of this generated `Address` as the _location_ of your own personal wallet! You can share it with anyone who wants to send you `cumulus` coins.

### Making a Transaction

If you would like to spend some of your cumulus coins, get the address of the wallet you wish to send them to, then try this:

```bash
What would you like to create?
   Wallet
 ❯ Transaction
💳  Enter recipient wallet address
>>> ef653f0f6f292b7a12392686ea03058045ad51c1
💵  Enter amount to send:
>>> 15
📬  Its in the mail!
>>>
```