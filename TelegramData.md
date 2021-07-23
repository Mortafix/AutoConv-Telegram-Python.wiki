# Overview
A _TelegramData_ object is the only object your custom functions need to have.  
When you define a function, there will always be a single required parameter, a _TelegramData_ instance.  
With all the parameters (specified below) you will have access to every Telegram data you will need.


# Doc
### Attributes
- `autoconv`: Autoconv instance.
- `update`,`context`: Telegram update and context.
- `telegram_id`: Telegram ID of the user.
- `udata`: `context.user_data` of the user.
- `sdata`: data for every state of the user.
- `message`: message info, if possibile, of the user.
- `exception`: last Python exception occurred.
- `users`: list of current authorized users.