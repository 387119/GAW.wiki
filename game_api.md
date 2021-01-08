## Функция для удалённого запроса
`$class->Remote($name,$data);`
- $name - строка имя запроса
- $data - массив параметров которые надо передать в запрос, может быть null
например `$class->Remote("nmUser/getGameDataEx");`
или с параметром `$class->Remote("nmFleet/getPlanetQuardInfo",{"ex_data":{"planet_id":"123_123_12"}});`

второй параметр может содержать весь необходимый набор параметров в виде многомерного массива, для большинства запросов это ex_data, но некоторые используют data, pd, надо учитывать этот момент при подготовке данных для передачи

потом введу умолчания некоторіе чтоб передавать меньше лишних параметров
такие как, если не указанна планка то по умолчанию считаем планку матернскую

Запросы которые были проверены и протестированны с их параметрами
параметры выделенные жирным передавать обязательно, остальные необязательные но возможные, в случае если параметр не передан он берётся по умолчанию из данных, 
__некоторые умолчания:__
- planet_id - mother, (можно поменять чтоб брало текущую активную планету, но думаю лучше оставить просто материнскую)

| raw | Точка | Описание | Параметры |
| --- | --- | --- | --- |
|+| api_account/auto_login | автологин с хешем пароля | pd: app_key,account_key,device_id,style,account_id,client_id |
|+| api_account/login|логин с незашифрованнім паролем|pd: app_key,acccount,style,psw,device_id,client_key|
|+| api_account/reg|регистрация логина|pd: app_key,acccount,style,psw,mail,device_id,client_key|
|-| nmActivity/getActivityList|Список подарков|ex_data:  skip=0,language, limit=0|
|-| nmActivity/getActivityReward|Взять доступный подарок|ex_data:  planet_id,language,**activity_id**|
|-| nmBuild/degrade|понизить уровень здания|ex_data: **planet_id**, **build_id**|
|-| nmBuild/finishDegrade|завершить понижение уровня|ex_data:  **planet_id**, **build_id**|
|-| nmBuild/finishUpgrade|завершить повышение уровня|ex_data:  **planet_id**, **build_id**|
|-| nmBuild/popResBank| |ex_data:  **planet_id,** **res_id, count**|
|-| nmBuild/pushResBank| |ex_data:  **planet_id,** **res_id, count**|
|-| nmBuild/setProductivity| |ex_data:  **planet_id,** **build_id, productivity**|
|-| nmBuild/upgrade|повісить уровень здания|ex_data:  planet_id, **build_id**|
|-| nmFleet/agreeUnionFleet|Прицепится к флоту/сейву|ex_data:  **planet_id, upshift=0, bring_ship[X]=Y (X-id корабля, Y-колво), rate=10, fleet_uid**|
|-| nmFleet/applyQuard|Приглос на размещение флота|ex_data:  **planet_id, target_user_id_array[0]=$target_user_id**|
|-| nmFleet/applyUnion|Кинуть приглос на совместную атаку|ex_data:  **fleet_uid,target_user_id_array[0]=$target_user_id**|
|-| nmFleet/cancelFleet|возврат флота|ex_data:  **fleet_uid**|
|+| nmFleet/getAllInfo|список флотов на вылете|ex_data:  null|
|-| nmFleet/getBackTime| |ex_data:  **fleet_uid**|
|-| nmFleet/getInviteUnionFleets|список приглосов на совместную атаку|ex_data:  planet_id|
|-| nmFleet/getPlanetQuardInfo| |ex_data:  planet_id|
|+| nmFleet/getRadarFleets|список атакующих в радаре|ex_data:  planet_id|
|-| nmFleet/overLooker| |ex_data:  planet_id|
|-| nmFleet/sentFleet|отправка флота|ex_data:  **end_pos,[[purpose_назначения_флотов|purpose]],upshift,bring_res[0,1,2],bring_ship[0..],rate,start_pos**|
|-| nmFriendEx/acceptFriend|принять в друзья|ex_data:  target_id|
|+| nmFriendEx/getRequestList|список заявок в друзья|ex_data:  null|
|+| nmFriend(Ex)/getFrientList|список друзей, без Ex не показывает онлайн|ex_data:  null|
|-| nmGalaxy/getGalaxyGroupInfo| |ex_data:  **galaxy_id, group_id**|
|-| nmItem/buyAndPresent|теоретически купить и подарить комуто|ex_data:  **receiver_name, id, count**|
|-| nmItem/buyItem|купить шмотку|ex_data:  **id, count**|
|+| nmItem/getItemCountInfo|список шмоток|ex_data:  null|
|+| nmItem/getItemPrice| |ex_data:  null|
|+| nmItem/useItem|использовать шмотку|ex_data:  (id,count,planet_id - стандартное использование шмотки) (planet_id,count,role_object=1,id,ex_id)|
|-| nmLogin/createUser|Создание пользователя для логина, если такового ещё нет account+serverid|data: server_id,token,publish,client_commit,language,app_key|
|+| nmLogin/enterGame|Вход в игру под командиром|data: server_id,spx_id,token,publish,client_commit,app_key,language,**user_id** |
|+| nmLogin/getUserList|Получение списка пользователей|data: app_key,token,publish,client_commit,server_id|
|-| nmLottery/lottery| |ex_data:  **count, select**|
|-| nmMail/getMailInfo|Прочитать письмо|ex_data:  **mail_uid,type**|
|+| nmMail/getMailList| |ex_data:  null|
|-| nmMerchant/exchangeItem| |ex_data:  **planet_id, shop_id**|
|-| nmPlanet/getPlanetData|инфа по планке|ex_data:  planet_id|
|-| nmPlanet/getPlanetInfo|более детальная инфа по планке|ex_data: planet_id|
|-| nmUnit/getSpacecraft|Инфа о кораблях верфи|ex_data:  planet_id|
|+| nmUnit/getUnitConfig| |ex_data:  null|
|-| nmUnit/product|Запустить стройку на космоверфи|ex_data:  **planet_id,count,unit_id**|
|-| nmUniverse/getUniverse|Посмотреть планеты в системе|ex_data:  planet_id=-1,**sid**,language, **gid**|
|+| nmUser/getGameDataEx|онлайн инфа|ex_data:  planet_id,item_config_version=(getItemPrice.data.version), count=20,tick=(prev.getGameDataEx.data.chat.tick),language|
|+| nmUser/getUserData|основная инфа о пользователе|ex_data:  null|
|+| nmUser/getUserPlanetList|список планет пользователя|ex_data:  null|
|-| nmUser/setUserName| |ex_data:  **new_name**|
|+| nmUser/tick|пинг, каждые 30 сек|ex_data: null|
| | nmUser/getCommander | информация о любом командире "детали в движке игры" |ex_data: **target_id** |

### Все возможные варианты удалённых запросов

Блок nmAccount выведен из эксплуатации и частично разбросан по другим 

- nmAccount/autoGame
- nmAccount/bindMail
- nmAccount/changePassward
- nmAccount/createUser
- nmAccount/enterGame
- nmAccount/enterGameEx
- nmAccount/getUserList
- nmAccount/guestReg
- nmAccount/login
- nmAchievement/getAchievementReward - взять подарок за задание
- nmAchievement/getActiveAchievements - список заданий
- nmActive/getActiveDescInfo
- nmActive/getActiveItem
- nmActive/getActiveValue
- nmActivity/getActivityInfo
- nmActivity/getActivitySurplusTime
- nmActivity/getCodeGift
- nmActivity/getEvent
- nmAlliance/agreeApply
- nmAllianceBoss/buyBoss
- nmAllianceBoss/getAllianceBossList
- nmAllianceBoss/getBossList
- nmAllianceBoss/getBossRank
- nmAllianceBoss/getBossReward
- nmAllianceBoss/sendBossFleet
- nmAlliance/createAllianec
- nmAlliance/createNews
- nmAlliance/deleteNews
- nmAlliance/dissolveAlliance
- nmAlliance/editNews
- nmAlliance/exitAlliance
- nmAlliance/expelMember
- nmAlliance/getAllianceInfo
- nmAlliance/getAlliancesInfo
- nmAlliance/getApplyList
- nmAlliance/getMemberList
- nmAlliance/getNewsInfo
- nmAlliance/getNewsList
- nmAlliance/getSelfAlliance
- nmAlliance/ignoreAllApply
- nmAlliance/ignoreApply
- nmAlliance/joinAlliance
- nmAlliance/promoteAlliance
- nmAlliance/setAllianceOfficial
- nmAlliance/setExplain
- nmAlliance/setNotice
- nmAllianceTec/getTecInfo
- nmAllianceTec/getTecsInfo
- nmAllianceTec/setPlunderRate
- nmAllianceTec/setRecycleRate
- nmAllianceTec/speedUp
- nmAllianceTec/upgrade
- nmAlliance/transferAlliance
- nmBuff/finishBuff
- nmBuff/getAllBuffDescInfo
- nmBuff/getAllBuffInfo
- nmBuff/getBuffInfo
- nmBuild/cancelDegrade
- nmBuild/cancelUpgrade
- nmBuild/refresh
- nmBW/completeOrders
- nmBW/createOrders
- nmBW/logInBW
- nmChat/getChat
- nmChat/sendChat
- nmChat/sendChatAlliance
- nmChat/sendChatTo
- nmCommander/getCommanderInfo
- nmConfig/getBuildConfig
- nmConfig/getScienceConfig
- nmConfig/getUnitConfig
- nmControl/create
- nmControl/donate
- nmControl/exchangeBlueprint
- nmControl/getBlueprintsConfig
- nmControl/getRecodeRanking
- nmControl/openAllianceControl
- nmControl/openBourse
- nmControl/openBourseByShopId
- nmControl/openControl
- nmControl/openDonate
- nmControl/openRemould
- nmControl/openWorkshop
- nmControl/remouldShip
- nmControl/upgrade
- nmFAQ/getFrequentlyAskedQuestions
- nmFeedback/getFeedbackInfo
- nmFeedback/insertFeedback
- nmFleet/battleSimulate
- nmFleet/getOneFleetInfo
- nmFleet/getQuardInfo
- nmFleet/getRadarFleetInfo
- nmFleet/getUnionFleetInfo
- nmFleet/getUnionInfo
- nmFleet/getUserQuardInfo
- nmFleet/ignoreInviteUnion
- nmFleet/reCallQuardFleet
- nmFleet/rePatriateQuardFleet
- nmFleet/rePatriateUnionFleet
- nmFleet/transferFleet
- nmFleet/upshiftFleet
- nmFriend/addBlack
- nmFriend/addFriend
- nmFriend/deleteBlack
- nmFriend/deleteFriend
- nmFriendEx/accedeBlacklist
- nmFriendEx/getBlacklist
- nmFriendEx/getFrientList
- nmFriendEx/ignoreAllRequest
- nmFriendEx/ignoreRequest
- nmFriendEx/relieveBlacklist
- nmFriendEx/relieveFriend
- nmFriendEx/requestFriend
- nmFriend/getBlackList
- nmGiftbag/reflushNormal
- nmGiftbag/reflushRecommend
- nmGift/getGiftInfo
- nmGift/obtainContinueLoginGift
- nmGift/obtainEveryDayGift
- nmGift/obtainLastLoginGift
- nmIAP/completeOrders
- nmIAP/createOrders
- nmItem/buyAndUseItem
- nmItem/getItemCount
- nmItem/getItemInfo
- nmItem/getPresentedList
- nmItem/getShowItem
- nmLanguage/getLanguageConfig

### блок nmLogin частично модифицирован
- nmLogin/autoGame
- nmLogin/autoLogin
- nmLogin/changePssward
- nmLogin/leadReg
- nmLogin/login
- nmLogin/setMail
- nmMail/collectMail
- nmMail/deleteCollect
- nmMail/deleteMail
- nmMail/getFPresentInfo
- nmMail/getFPresentItem
- nmMail/getMailText
- nmMail/getNewMailCount
- nmMail/getSPresentFleet
- nmMail/getSPresentFleetInfo
- nmMail/getSPresentInfo
- nmMail/getSPresentItem
- nmMail/sendMail
- nmMail/sendMail2
- nmMail/shareMail2Alliance
- nmMail/shareMail2Friend
- nmMerchant/getMerchant
- nmMerchant/openMerchant
- nmNews/getNewsList
- nmNews/getUnreadNewsCount
- nmNews/openNews
- nmPlanet/abandonPlanet
- nmPlanet/getPlanetRes - список ресов на планке, посмотреть чужую не даёт
- nmPlanet/movePlanet
- nmPlatform91/completeOrders
- nmPlatform91/createOrders
- nmPlatform91/logIn91
- nmPlatform91/updateOrders
- nmPVP/getPVPActivityInfo
- nmPVP/getPVPActivityList
- nmPVP/getPVPRank
- nmPVP/getPVPReward
- nmPVP/sendBossFleet
- nmRanking/getAllianceRanking
- nmRanking/getBattleRanking
- nmRanking/getScoreRanking
- nmRanking/getSelfBattleRanking
- nmRanking/getSelfScoreRanking
- nmRanking/getSelfWreckRanking
- nmRanking/getWreckRanking
- nmRecharge/getRechargeList
- nmShip/finishRepairShips
- nmShip/getRepairableShips
- nmShip/repairShips
- nmString/getGameErrorCode
- nmTaskEx/completeTask
- nmTaskEx/getTaskList
- nmTask/finishTask
- nmTask/flashTask
- nmTask/getAllTaskInfo
- nmTask/getAllTaskListInfo
- nmTask/getFinishTaskCount
- nmTask/getTaskDescInfo
- nmTask/getTaskListDescInfo
- nmTec/cancelUpgrade
- nmTec/finishUpgrade
- nmTec/refresh
- nmTec/upgrade
- nmTimeActivity/getGiftBoxCount
- nmTimeActivity/getGiftBoxRecode
- nmTimeActivity/getGiftBoxs
- nmTimeActivity/getTimeActivity
- nmTimeActivity/getTimeActivitys
- nmTimeActivity/openGiftBox
- nmTimeActivity/openGiftBoxs
- nmUnit/finishProduct
- nmUnit/finishRepair
- nmUnit/getRepairableInfo
- nmUnit/refresh
- nmUnit/repairFleet
- nmUniverse/flushNPCByPos
- nmUniverse/getUniverseInfo
- nmUser/getCommander
- nmUser/getGameData
- nmUser/getGuideState
- nmUser/gradeReward
- nmUser/reCharge
- nmUser/setCommanderIcon
- nmUser/setCommanderSign
- nmUser/setGuideState
- nmUser/setNationality
- nmVip/getVipDescInfo
- nmVip/getVipInfo
- nmVip/getVipPrerogative

