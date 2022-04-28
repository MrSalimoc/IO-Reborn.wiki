The Sensor peripheral is a block used to get every entities in a radius of max 20 blocks.

# Functions

## getMaxRange
  **Description:**

  > Get max scan range

  **Parameters:**

  ```
  ()
  ``` 

  **Return Values:**

  > number

  ```LUA
  local sensor = peripheral.find("sensor")

  print(sensor.getMaxRange()) --This should return 20
  ```
<hr>

## getRange
  **Description:**

  > Get the current scan range of the peripheral

  **Parameters:**

  ```
  ()
  ```

  **Return Values:**

  > number

  ```LUA
  local sensor = peripheral.find("sensor")

  print(sensor.getMaxRange()) --This should return 20
  sensor.setRange(15)
  print(sensor.getMaxRange()) --This should return 15
  ```
<hr>

## setRange
  **Description:**

  > Set the scan range of the peripheral

  **Parameters:**

  ```
  (range)
  ```

  `bool` The range as a number

  **Return Values:**

  > nothing.

  ```LUA
  local sensor = peripheral.find("sensor")

  print(sensor.getMaxRange()) --This should return 20
  sensor.setRange(15)
  print(sensor.getMaxRange()) --This should return 15
  ```
<hr>

## getTargets
  **Description:**

  > Get every entities in the scan range radius of the peripheral

  **Parameters:**

  ```
  ()
  ``` 

  **Return Values:**

  > table containing every entities.

  ```LUA
  local sensor = peripheral.find("sensor")

  print(sensor.getTargets()) --This should return every name of entities in the radius of scan
  ```
<hr>

## getTargetDetails
  **Description:**

  > Set the label of the peripheral

  **Parameters:**

  ```
  (key)
  ```

  `key` The name of the entity    

  **Return Values:**

  > nothing.

  ```LUA
  --TODO
  ```
<hr>