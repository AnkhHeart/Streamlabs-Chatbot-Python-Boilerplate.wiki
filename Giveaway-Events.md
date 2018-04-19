# Giveaway Start
```json
{
  "event": "EVENT_GIVEAWAY_START",
  "data": {
    "command": "!raffle",
    "prize": "cookie",
    "permission": "Everyone",
    "info": "",
    "fee": 10,
    "is_timed": false,
    "timer": 1,
    "use_cost": false,
    "use_multi_entry": false,
    "max_tickets": 2,
    "currency_name": "Clouds",
    "entries": [
      {
        "userid": "ankhheart/4598794548/UXM_g-vEyFpCu9R7BL4O32gw",
        "name": "ankhheart",
        "tickets": 1
      },
      {
        "userid": "mohammedbaraax1/5689751416/UCM_g-eVyFpCu9R7BL5049gw",
        "name": "mohammedbaraax1",
        "tickets": 1
      },
    ]
  }
}
```
# Giveaway End
```json
{
  "event": "EVENT_GIVEAWAY_STOP",
  "data": {}
}
```
# Giveaway Abort
```json
{
  "event": "EVENT_GIVEAWAY_ABORT",
  "data": {}
}
```
# Giveaway Enter
```json
{
  "event": "EVENT_GIVEAWAY_ENTER",
  "data": {
    "userid": "ankhheart/4598794548/UXM_g-vEyFpCu9R7BL4O32gw",
    "name": "ankhheart",
    "tickets": 1
  }
}
```
# Giveaway Update
```json
{
  "event": "EVENT_GIVEAWAY_UPDATE",
  "data": {
    "userid": "ankhheart/4598794548/UXM_g-vEyFpCu9R7BL4O32gw",
    "name": "ankhheart",
    "tickets": 10
  }
}
```
# Giveaway Winner
```json
{
  "event": "EVENT_GIVEAWAY_WINNER",
  "data": {
    "userid": "ankhheart/4598794548/UXM_g-vEyFpCu9R7BL4O32gw",
    "name": "ankhheart",
    "tickets": 10
  }
}
```