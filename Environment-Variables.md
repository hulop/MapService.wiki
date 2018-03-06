# for Server behavior
|Key|Type|Description|Default|
|---|---|---|---|
|AUDITOR_API_KEY|String|API key for logging API|
|EDITOR_API_KEY|String|API key for map edit API|
|ENABLE_MAP_ACCESS|String|admin,auditor,editor|
|ELEVATOR_WEIGHT|Number|weight for elavator route|300|
|ESCALATOR_WEIGHT|Number|weight for escalator route|100|
|STAIR_WEIGHT|Number|weight for stair route|300|
|HULOP_NAVI_DB|String|db name for MongoDB|navi_db|
|SUPPORT_AGREEMENT|Bool|agreement is supported at initial use|false|
|SUPPORT_QUESTION|Bool|question is supported at initial use|false|

# for Conversation
|Key|Type|Description|Default|
|---|---|---|---|
|CONV_API_KEY|String|API key for conversation service|
|CONV_MAP_APIKEY|String|auditor API key of MapService|
|CONV_MAP_SERVICE|URL|URL of MapService|
|CONV_WATSON_PASSWORD|String|password of Watson Conversation Service|
|CONV_WATSON_USERNAME|String|user name of Watson Conversation Service|
|CONV_WATSON_WORKSPACE_EN|String|English workspace id of Watson Conversation Service|
|CONV_WATSON_WORKSPACE_JA|String|Japanese workspace id of Watson Conversation Service|

# for Javascript
|Key|Type|Description|Default|
|---|---|---|---|
|HULOP_DO_NOT_USE_SAVED_CENTER|Bool|do not restore last map location|false|
|HULOP_INITIAL_LOCATION|JSON object|lat,lng,floor|COREDO Muromachi|
|HULOP_INITIAL_ROTATION_MODE|Number|0:North-up, 1:Head-up, 2:Route-up|1|
|HULOP_MAX_RADIUS|Number|max radius for loading route data|500|
|HULOP_DEFAULT_SHOW_LABELS_ZOOMLEVEL|Number|show facility name when map zoom level >= level|
|HULOP_TILE_ATTR|HTML|Attribution for the tile|
|HULOP_TILE_SERVER|URL|Tile url pattern|

BOOL: true|false