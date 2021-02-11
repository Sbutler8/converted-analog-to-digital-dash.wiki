![image](https://github.com/Sbutler8/analog-to-digital-dash/blob/main/DB.png)

# Users
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`name`| string | not null, unique|
|`hashedPassword` | string| not null|
|`gpsPermission` | boolean| not null, default=True|
|`pic`| string| null |

* `Users` belongsToMany `Cars`
  * #### JS Implementation
      * `const columnMapping = {
           through: 'UsersAndCars', // This is the model name referencing the join table.
           otherKey: 'carId',
           foreignKey: 'userId'
       }`
      * `User.belongsToMany(models.Car, columnMapping);`
  * #### Flask Implementation
     ![image](https://github.com/Sbutler8/analog-to-digital-dash/blob/main/UsersAndCars_Model.png)  

# Cars
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`name`| string | null, unique|
|`year`| integer | not null|
|`make` | string| not null|
|`model`| string | not null |
|`vin`| string | null|
|`userId`| integer | not null, foreign key |

* `userId` references `Users`
* `Cars` belongsToMany `Users`
  * #### JS Implementation
      * `const columnMapping = {
           through: 'UsersAndCars', // This is the model name referencing the join table.
           otherKey: 'userId',
           foreignKey: 'carId'
       }`
      * `Car.belongsToMany(models.User, columnMapping);`
  * #### Flask Implementation
     * see image above

# CarsAndUsers
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null|
|`userId`| integer| not null, foreign key |
|`carId`| integer| not null, foreign key |

* `userId` references `Users`
* `carId` references `Cars`
* #### Flask Implementation
     * see image above

# MapBookmarks
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`name` | string | not null|
|`lat`| float | not null|
|`lon`| float | not null|
|`userId`| integer| not null, foreign key |

* `userId` references `Users`
* `MapBookmarks` belongsTo `Users`
  * #### JS Implementation
      * `MapBookmark.belongsTo(models.User, { foreignKey: 'userId' });`
  * #### Flask Implementation
     ![image](https://github.com/Sbutler8/analog-to-digital-dash/blob/main/MapBookmark_Model.png)  

# OBD
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`code` | string | not null, unique|
|`urgency`| integer | null|
|`urgency_desc`| text| null|
|`effect_on_vehice`| text| null|
|`responsible_system`| text| null|
|`layman_definition`| text| null|
|`tech_definition`| text| null|
|`carId`| integer| not null, foreign key|

* `carId` references `Cars`
* `OBDs` belongsTo `Cars`
  * #### JS Implementation
      * `OBD.belongsTo(models.Car, { foreignKey: 'carId' });`
  * #### Flask Implementation
     ![image](https://github.com/Sbutler8/analog-to-digital-dash/blob/main/OBD_Model.png)  
