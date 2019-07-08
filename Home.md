
### **CMD_LOGIN** _use identity and password sign in the server_
* identity
* password

### **CMD_LOGOUT** _user sign out_


### **CMD_QUERY_PLAYER** _query user self informations_
* player_id

### **CMD_QUERY_BALANCE** _query user balance_


### **CMD_QUERY_GAME** _query all games_


### **CMD_WATCH** _request watch a game table_
* game_id

### **CMD_UNWATCH** _request unwatch a game table_
* game_id

### **CMD_JOIN** _request join a game_
* game_id
* sn
* buyin

### **CMD_LEAVE** _request leave a game_
* game_id

### **CMD_RAISE** _texas hold' em raise command_
* game_id
* amount

### **CMD_FOLD** _texas hold' em fold command_
* game_id

### **CMD_QUERY_SEATS** _query game's setas information_
* game_id

### **CMD_OUT** _request out a game_
* game_id
* sn
* buyin

### **NOTIFY_ACOUNT** _account balance bets and inplay bets_
* balance
* inplay

### **NOTIFY_GAME** _one game table summary_
* game_id
* name
* limit
* seats
* require
* joined

### **NOTIFY_GAME_DETAIL** _one game table details_
* game_id
* pot
* stage
* limit
* seats
* require
* joined

### **NOTIFY_GAME_START** _current game start_
* game_id

### **NOTIFY_GAME_END** _current game end_
* game_id

### **NOTIFY_GAME_CANCEL** _current game cancel_
* game_id

### **NOTIFY_STAGE** _texas hold'em - current stage begin or within_
* game_id
* stage

### **NOTIFY_STAGE_END** _texas hold'em - current state over_
* game_id
* stage

### **NOTIFY_BUTTON** _texas hold'em - current game button _
* game_id
* b

### **NOTIFY_SB** _texas hold'em - current game small blind_
* game_id
* sb

### **NOTIFY_BB** _texas hold'em - current game big blind_
* game_id
* bb

### **NOTIFY_RAISE** _texas hold'em - player raise bets_
* game_id
* player_id
* sn
* raise
* call

### **NOTIFY_ACTOR** _current game actor player_
* game_id
* player_id
* sn
* timeout

### **NOTIFY_JOIN** _current game join a new player on sn seat_
* game_id
* player_id
* sn
* buyin
* nick
* photo

### **NOTIFY_LEAVE** _current game leave a player from sn seat_
* game_id
* sn
* player_id

### **NOTIFY_GAMES_LIST_END** _notify hall's games size_
* size

### **NOTIFY_SEATS_LIST_END** _notify one game's seats size_
* size

### **NOTIFY_WATCH** _notify player watch game_
* game_id
* player_id

### **NOTIFY_UNWATCH** _notify player unwatch game_
* game_id
* player_id

### **NOTIFY_SIGNIN** _notify sign in successful_
* player_id

### **NOTIFY_ERROR** _notify some error_
* error

### **NOTIFY_SEAT** _texas hold'em - one sn seat detail in the game_
* game_id
* sn
* state
* player_id
* inplay
* bet
* nick
* photo

### **NOTIFY_BETTING** _texas hold'em - player must betting_
* game_id
* player_id
* sn
* call
* min
* max

### **NOTIFY_DRAW** _texas hold'em - game deal one card to self_
* game_id
* player_id
* sn
* card

### **NOTIFY_PRIVATE** _texas hold'em - game deal one card to other player_
* game_id
* player_id
* sn
* card

### **NOTIFY_SHARED** _texas hold'em - game deal one shared card to table_
* game_id
* card

### **NOTIFY_HAND** _texas hold'em - game showdown player hand_
* game_id
* player_id
* sn
* rank
* high1
* high2
* suit

### **NOTIFY_CARDS** _texas hold'em - game showdown player cards_
* game_id
* player_id
* sn
* cards

### **NOTIFY_WIN** _texas hold'em - player win amount in the game_
* game_id
* player_id
* sn
* amount

### **NOTIFY_PLAYER** _texas hold'em - notify player nickname and gravatar_
* player_id
* nick
* photo

### **NOTIFY_FOLD** _texas hold'em - notify sn player fold_
* game_id
* sn

### **NOTIFY_OUT** _texas hold'em - notify player out_
* game_id
* player_id
