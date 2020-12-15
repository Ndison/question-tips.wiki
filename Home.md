1. * * 1. @Transactional
1. * * When commenting on a method using a transaction, try...Throw a RuntimeException when catching
1. * * 2. nullPoint
1. * * A logical error in passing a value will also result in a null pointer being reported directly. The two module methods skip over the null pointer
1. * * 3. Logical deletion
1. * * The is_DELETE field can be directly set to 0 in the SQL query statement, such as:Select * from user_activity_center where 1 = 1 and is_delete = 0, it found out are logically have been deleted, but deleted state (1), there is still a database implementation logic delete method only need to determine whether is equal to 1 (deleted) field is_delete direct assignment is not equal to 1 to 1, logic deleted to judge whether the object is empty, logic to write in the innermost if..else
1. * * 4. Save the front-end transmission time as a string and then rotate the date
1. * * We need to define one more Dto (that is, the parameter to be passed or displayed by the front end). The Dto defines the time type as String. The Dto method is careful not to use any annotation related to the entity class, and the time received is then used with Dateutil
1. * * 5. Time comparison
1. * * Just use before (<) and after (>)
1. * * 6. Current timestamp
1. * * long timeStamp = System.currentTimeMillis();
1. * * String date = String.valueOf(timeStamp);
1. * * You can also use your own DateUtil utility classes
1. * * 7. Logical query for fields that do not exist in the database
1. * * Query for fields that do not exist in the database, but can determine assignments by the fields of the database, such as:
1. * * if(status != null){
1. * *     String date = DateUtils.getNowTime(DateUtils.DATE_FORMAT_DATETIME);
1. * *     if(status == 0){
1. * *         sql.append(" and start_time >= ? ");
1. * *         param.add(date);
1. * *     } else if(status == 1){
1. * *         sql.append(" and start_time <= ? and end_time >= ? ");
1. * *         param.add(date);
1. * *         param.add(date);
1. * *     } else if(status == 2){
1. * *         sql.append(" and end_time <= ? ");
1. * *         param.add(date);
1. * *     }
1. * * }
1. * * The status field does not exist, but can be determined by, for example, whether the start time of the query is greater than the current time
1. * * 8. About getting users who are currently logged in in the background
1. * * The inheritable BaseController uses the getUserId method to get the parameters passed in through an HttpServletRequest request
1. * * 9. The APP interface
1. * * Than up one interface to preach a token, use getUserInfoByToke (MineService in the method, and use it every time you want to inject MineService) method receives the token and obtain user information, UserInfoBase entity (peanut diary user table entity), with a List of storage redisService redisService () of the get method to get the cache, judge not value through Feign method returns as a result, the set value into the cache, carries on the value judgment,Return the result at the end
1. * * 10. Time type considerations for database tables
1. * * In some scenarios, TIMESTAMP is considered instead of DATETIME, both types can express the time in the "yyyy-MM-DD HH: MM: SS" format. TIMESTAMP only needs 4 bytes of length, can store in the range of (1970-2038), and the time displayed varies from time zone to time zone.
1. * * The DATETIME type, on the other hand, takes eight bytes, is time-zone insensitive, and can be stored for a range of (1001-9999) years.
1. * * 11. Customize entity fields
1. * * When mapping fields that are not in the database table, we can add the @transient annotation to its entity class to indicate that the property is not a mapping to a field in the database table and will be ignored by the ORM framework.Otherwise, the ORM framework defaults to @basic.
1. * * 12. About Entity Conversion (Entity vs. DTO conversion)
1. * * When there are too many fields to pass to the front end, consider adding a DTO and then using Beanutils.copyProperties for entity conversion
1. * * Example:
1. * * CoinGoodsLogDTO coinGoodsLogDTO = new CoinGoodsLogDTO();
1. * * if(code == CoinCodeEum.convertGoods){
1. * * CoinGoodsLog coinGoodsLog = coinGoodsLogDao.getGoodsConverForUser(userId, businKey);
1. * * BeanUtils.copyProperties(coinGoodsLog, coinGoodsLogDTO);
1. * * 13. Note when using order by and group by
1. * * The fields that appear in Order BY must be added to group BY to work properly
1. * * Example:
1. * * GROUP BY user_id, update_time ORDER BY update_time DESC LIMIT 1
1. * * 14. Use of the Scheduled tasks @scheduled annotation
1. * * A special character allowed by the field value
1. * * 0 minus 59 seconds, minus * /
1. * * 0 minus 59, minus * /
1. * * Hours 0 minus 23, minus * /
1. * * Date 1-31, - *?W/L C
1. * * January is minus 12, minus * /
1. * * Monday, 1-7, - *?L/C #
1. * * 1970-2099, - * /
1. * * The "*" character is used to specify all values.
1. * * Example:
1. * * 0 0 10,14,16 * * ? 每天上午10点，下午2点，4点
1. * * 0 0/30 9-17 * * ?   朝九晚五工作时间内每半小时
1. * * 0 0 12 ? * WED 表示每个星期三中午12点 
1. * * "0 0 12 * * ?" 每天中午12点触发 
1. * * "0 15 10 ? * *" 每天上午10:15触发 
1. * * "0 15 10 * * ?" 每天上午10:15触发 
1. * * "0 15 10 * * ? *" 每天上午10:15触发 
1. * * "0 15 10 * * ? 2005" 2005年的每天上午10:15触发 
1. * * 15.JPA native framework usage note
1. * * Mode of inheritance JPA, injection is the whole entity, introduced to the primary key, all methods mapping also only can find corresponding JPA entities, as if for the business logic there is no need to add the database fields, in the use of the JPA native methods such as: the.findall (), getOne () will be submitted to the entity fields can't find the abnormal information, if there is need to use these methods, could write an additional separate entity, dedicated to the field of the business logic, and then use the original entity can solve the.findall framework such as native method cannot be used
1. * * Example:
1. * * 数据库查询实体：
1. * * @Entity
1. * * public class UserCoinAll extends UserCoinBase {
1. * *     private String userMobile; 
1. * *     private String userNickName; 
1. * *     private Integer areaCode; 
1. * *     private Integer totalCoins; 
1. * * 业务逻辑实体：
1. * * @Entity
1. * * public class UserCoin extends UserCoinBase {
1. * * }
1. * * This is done to avoid framework methods not being used
1. * * 16.H5 interface takes a single value
1. * * Sometimes a certain entity field is too many, but in H5, only one value needs to be fetched, such as the value of my flower, then a Map object can be created to store the required fields, get the key from Redis, convert it into an object, then value from the object, put it into the Map, and return jsonResult, example:
1. * * Map<String, Object> map = new HashMap<>();
1. * * String userCoin = redisTemplate.opsForValue().get(USER_COIN_KEY + userInfo.getUserId());
1. * * if (StringUtils.isNotBlank(userCoin)) {
1. * *     UserCoinBase coin = JsonUtils.jsonToPojo(userCoin, UserCoinBase.class);
1. * *     map.put("coins", coin.getCoins());
1. * * return JsonResult.ok(map);
1. * * 17. Use of Map transitions
1. * * To meet business needs field does not accord with the actual database field, or take a field need only part of the field, consider using an entity to the original database operations, to create a new List to store json format, create a new dtos (required field), will be found out the value of the original entity one-to-one to DTO field, create a Map array, used to store the above List and related fields, through objectToJson will Map the data into a json object, return a json
1. * * //查出相关数据
1. * * UserTask sysTask = userTaskDao.findEntityById(8L);
1. * * //创建用来存放dto数据的数组
1. * * List<UserTaskOrderDto> ordTaskList = new ArrayList<>();
1. * * UserTaskOrderDto dto = new UserTaskOrderDto();
1. * * dto.setTaskId(sysTask.getId());
1. * * dto.setTaskName(sysTask.getName());
1. * * dto.setType(sysTask.getType());
1. * * dto.setOnlineTime(sysTask.getCreateTime());
1. * * if (sysTask.getStatus() == 1){
1. * *     dto.setOfflineTime(DateUtils.addDay(sysTask.getCreateTime(),365));
1. * * }else {
1. * *     dto.setOfflineTime(new Date());
1. * * }
1. * * dto.setUpdatetime(new Date());
1. * * //把数据塞到数组里
1. * * ordTaskList.add(dto);
1. * * //创建用来返回Json的Map数据
1. * * Map<String, Object> ordTaskListMap = new HashMap<>();
1. * * ordTaskListMap.put("utime", DateUtils.formatDate(new Date()));
1. * * ordTaskListMap.put("datas", ordTaskList);
1. * * //Json数据
1. * * String ordTaskListStr = JsonUtils.objectToJson(ordTaskListMap);
1. * * 18. The use of ON DUPLICATE KEY UPDATE in SQL
1. * * The purpose of the ON DUPLICATE KEY UPDATE syntax is to solve the problem that when there is a DUPLICATE in the UNIQUE index or primary KEY in the table, the UPDATE operation will be performed, returning the value 2, or if there is no DUPLICATE, the INSERT operation will be performed, returning the value 1.
1. * * Example:
1. * * insert into user_coin(user_id, coins, create_time) VALUES (?1,?2,CURRENT_TIME) ON DUPLICATE KEY UPDATE coins = coins + ?2,update_time = CURRENT_TIME
1. * * Absolute value: Math.ABS
***

***
