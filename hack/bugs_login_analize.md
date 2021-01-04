<poem>
201 - выдаётся если id пользователя не привязанно к тому логину под которым зашли

http ссылка логина
http://ing0042.sphinxjoy.net/ING004/n/WebServer/Web/sogame/newControl/nmLogin/enterGame
Ещё есть ссылка создания пользователя
http://ing0042.sphinxjoy.net/ING004/n/WebServer/Web/sogame/newControl/nmLogin/createUser

для логина и создания используется следующий php скрипт
newControl/nmLogin.php

из этого делаем вывод что последняя часть в http запросе это функция в файле (enterGame, createUser, и возможно ещё.)

Функция: enterGame
попытаемся составить порядок проверки данных

при попытке логина любого пользователя с пустыми параметрами common_data, data
Line Number: 46, Undefined index: token
Line Number: 47, Undefined index: user_id 
Line Number: 48, Undefined index: server_id
Line Number: 50, Undefined index: app_key
Line Number: 51, Undefined index: publish
Line Number: 52, Undefined index: client_commit
Line Number: 55, Undefined index: device_uid
Возврат: 152 

Если не указать data->client_commit и/или server_id то получаем ошибку 201 (сервер не существует)


Нормальный пользователь: Если не указать common_data но указать data полностью то
Line Number: 55, Undefined index: device_uid
Возврат: успешный логин

Забаненый пользователь: Если не указать common_data но указать data полностью то
Line Number: 55, Undefined index: device_uid
Возврат: 191 (бан)

Любой пользователь: common_data пусто, data заполненно все кроме user_id
Line Number: 47, Undefined index: user_id
Line Number: 55, Undefined index: device_uid
Возврат: -1

по анализу порядок обработки и вывода ошибок
необязательно - spx_id, и весь common_data

152 - app_key,publish
151 - token
201 - client_commit, server_id
191 - бан

судя по анализу параметр device_uid пытается считаться но не получается при любом варьировании с переменными и проверка на бан происходит после считывания девайса, это может говорить о том что этот параметр может использоваться разработчиками для определения тех девайсов которые могут входить в спец режиме в игру, возможно по этому параметру определяется "is_developer"

Функция: createUser
Line Number: 200, Undefined index: token
Line Number: 201, Undefined index: server_id
Line Number: 203, Undefined index: app_key
Line Number: 204, Undefined index: publish
Line Number: 205, Undefined index: client_commit
error:152

152 - publish,app_key
151 - token
201 - client_commit,server_id
-1 - при указании всех правильных данных (как для забаненого так и не для забаненного пользователя), 

судя по тому когда возвращается ошибка -1 я могу сделать вывод что -1 это неопознанная ошибка на стороне сервера так как она явно не описана, так как идёт работа с базой то скорей всего -1 возвращается тогда когда запрос к базе не смог вернуть ожидаемого результата, а это говорит о том что -1 означает, что входящие данные не фильтруются а передаются в базу напрямую, тоесть те запросы которые возвращают -1 в качестве ошибки можно пробовать пробивать на предмет sql иньекций.

есть ещё один алгоритм создания пользователя: берутся значения id логина и server_id совмещаются вместе и происходит попытка создания пользователя нового, но неполучается так как таковой уже существует в базе, и скорей всего этот путь и работает так как при указании пустого common_data ошибок не выдаётся а следовательно значения user_id и user_name не обязательные, что говорит о том что сервер их определяет сам.

</poem>

--------------
<poem>

Message:  Undefined index: finish_time
Filename: models/mc_flush.php
Line Number: 59

Message:  Undefined index: state
Filename: models/mc_flush.php
Line Number: 60

{"error":0,"config_version":null,"session":"9bd67b0c10190ca64e1e3ce9094e31fb","account_id":21518698,"user_id":21518698101,"set_name":1,"user_name":"btt10453671","is_developer":0,"developer_url":"","open_tapjoy":0,"global_buffs":{"r0_pro":{"value":0,"time":0},"r1_pro":{"value":0,"time":0},"r2_pro":{"value":0,"time":0},"ship_pro_speed":{"value":0,"time":0},"ship_pro":{"value":0,"time":0},"ship_pro_consume":{"value":0,"time":0},"fleet_repair":{"value":0,"time":0},"fleet_speed":{"value":0,"time":0},"free_move":{"value":0,"time":0},"peace_protocol":{"value":0,"time":0}}}

</poem>
---------------
<poem>
<p>Severity: Notice</p>
<p>Message:  Undefined index: skip</p>                                                                                                                                                        
<p>Filename: newControl/nmActivity.php</p>
<p>Line Number: 134</p>                                                                                                                                                                       

</div><div style="border:1px solid #990000;padding-left:20px;margin:0 0 10px 0;">

<h4>提示信息</h4>

<p>Severity: Notice</p>                                                                                                                                                                       
<p>Message:  Undefined index: limit</p>                                                                                                                                                       
<p>Filename: newControl/nmActivity.php</p>                                                                                                                                                    
<p>Line Number: 135</p>              
</poem>