# Energy Meter
The Energy Meter peripheral is a block used for measuring, counting, blocking and allowing energy to flow.

# Functions

## getEnergyFaces
  **Description:**

  > Get every faces that provides energy

  **Parameters:**

  ```
  ()
  ``` 

  **Return Values:**

  > table containing side and energy provided

  ```LUA
  local energyMeter = peripheral.find("energyMeter")
  local energyFaces = energyMeter.getEnergyFaces()

  print(energyFaces); --This will return a table with key = face, value = transferedEnergy
  ```
<hr>

## getConnectedFaces
  **Description:**

  > Get every faces connected

  **Parameters:**

  ```
  ()
  ```

  **Return Values:**

  > table containing connected sides

  ```LUA
  local energyMeter = peripheral.find("energyMeter")
  local faces= energyMeter.getConnectedFaces()

  print(faces); --This will return a table sides
  ```
<hr>

## isOutputAllowed
  **Description:**

  > Get if energy can flow through or not

  **Parameters:**

  ```
  ()
  ```

  **Return Values:**

  > true if allowed, false if not allowed.

  ```LUA
  local energyMeter = peripheral.find("energyMeter")
  
  print(energyMeter.isOutputAllowed()) -- By default it will return true
  energyMeter.setAllowOutput(false)
  print(energyMeter.isOutputAllowed()) -- Will return false
  ```
<hr>

## setAllowOutput
  **Description:**

  > Set if the energy can flow or not

  **Parameters:**

  ```
  (bool)
  ```

  `bool` The state   

  **Return Values:**

  > nothing.

  ```LUA
  local energyMeter = peripheral.find("energyMeter")
  
  print(energyMeter.isOutputAllowed()) -- By default it will return true
  energyMeter.setAllowOutput(false)
  print(energyMeter.isOutputAllowed()) -- Will return false
  ```
<hr>

## setLabel
  **Description:**

  > Set the label of the peripheral

  **Parameters:**

  ```
  (name)
  ```

  `name` The string that contains the name    

  **Return Values:**

  > nothing.

  ```LUA
  local energyMeter = peripheral.find("energyMeter")
  
  print(energyMeter.getLabel()) -- By default it will return "Energy Meter"
  energyMeter.setLabel("MrSalimoc")
  print(energyMeter.getLabel()) -- Will return "MrSalimoc"
  ```
<hr>

## getLabel
  **Description:**

  > Get the label of the peripheral

  **Parameters:**

  ```
  ()
  ```

  **Return Values:**

  > string as the name of the peripheral.

  ```LUA
  local energyMeter = peripheral.find("energyMeter")
  
  print(energyMeter.getLabel()) -- By default it will return "Energy Meter"
  energyMeter.setLabel("MrSalimoc")
  print(energyMeter.getLabel()) -- Will return "MrSalimoc"
  ```
<hr>

## getCount
  **Description:**

  > Get the count of energy

  **Parameters:**

  ```
  ()
  ```

  **Return Values:**

  > number as the energy flow counter.

  ```LUA
  local energyMeter = peripheral.find("energyMeter")
  
  print(energyMeter.getCount()) -- This will return every FE/t that has flowed through the block
  ```
<hr>

## getCountAndReset
  **Description:**

  > Get the count of energy and reset it

  **Parameters:**

  ```
  ()
  ```

  **Return Values:**

  > number as the energy flow counter.

  ```LUA
  local energyMeter = peripheral.find("energyMeter")
  
  print(energyMeter.getCountAndReset()) -- This will return every FE/t that has flowed through the block and reset it to 0
  ```
<hr>

## getTransferRate
  **Description:**

  > Get the current energy flowing rate through the block

  **Parameters:**

  ```
  ()
  ```

  **Return Values:**

  > number as the energy current flow.

  ```LUA
  local energyMeter = peripheral.find("energyMeter")
  
  print(energyMeter.getTransferRate()) -- This will return current FE/t flowing through the block
  ```
<hr>