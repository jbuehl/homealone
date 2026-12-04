# `ControlGroup`**&#x20;Class Documentation**

## **Overview**

The `ControlGroup` class represents a collection of `Control` objects whose states can be changed together through a single group-level operation.

A `ControlGroup` allows multiple controls to be treated as one logical control. Each group state can define a corresponding state for every individual control, allowing complex combinations of control settings to be selected using a single state value.

For example, a group could represent a lighting configuration in which:

- State 0 turns all lights off.
- State 1 turns on the living room lights.
- State 2 turns on the living room and kitchen lights.
- State 3 turns on all lights.

The class inherits from `SensorGroup` and extends its functionality with control-specific state management, asynchronous execution, and optional synchronization between member controls.

## **Class Definition**

```
class ControlGroup(SensorGroup):
```

## **Constructor**

```
def __init__(self, name, controlList, stateMode=False, wait=False,             follow=False, states=None, setStates=None,             type="controlGroup", **kwargs):
```

### **Parameters**

| Parameter     | Type        | Default          | Description                                                                                                                                  |
| ------------- | ----------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`        | str         | Required         | Name assigned to the control group.                                                                                                          |
| `controlList` | list        | Required         | List of controls to include in the group. Each entry can be a `Control` object or a tuple/list containing a `Control` and its state mapping. |
| `stateMode`   | bool / None | `False`          | Determines how the group's current state is reported.                                                                                        |
| `wait`        | bool        | `False`          | Determines whether group state changes execute synchronously or in a separate thread.                                                        |
| `follow`      | bool        | `False`          | If `True`, changes to any member control are propagated to all other controls in the group.                                                  |
| `states`      | list / None | `None`           | State definitions passed to the parent `SensorGroup` constructor.                                                                            |
| `setStates`   | dict / None | `None`           | Dictionary defining the available group states and their associated display names.                                                           |
| `type`        | str         | `"controlGroup"` | Object type identifier.                                                                                                                      |
| `**kwargs`    | dict        | —                | Additional keyword arguments passed to the `SensorGroup` constructor.                                                                        |

### **The&#x20;**`controlList`**&#x20;Parameter**

The `controlList` parameter supports two formats.

**1. Controls with default state mappings**

A list of individual `Control` objects:

```
controlList = [    control0,    control1,    control2]
```

When using this format, the state mapping for each control is determined as follows:

- If `setStates` is provided, the keys of `setStates` are used as the control's state list.
- Otherwise, the default state list `[Off, On]` is used.

**2. Controls with explicitly defined state mappings**

A list of tuples or lists, each containing a control and a list of states:

```
controlList = [    (control0, [Off, On, On]),    (control1, [Off, Off, On]),    (control2, [On, Off, On])]
```

Each state list defines the state that its corresponding control should assume for each possible state of the `ControlGroup`.

For example, the mappings above produce the following behavior:

| Group state | control0 | control1 | control2 |
| ----------- | -------- | -------- | -------- |
| 0           | Off      | Off      | On       |
| 1           | On       | Off      | Off      |
| 2           | On       | On       | On       |

The position of each value in the control's state list corresponds to the position of the associated group state in `setStates`.

All explicitly defined state lists should have the same number of entries as there are group states.

## **State Management**

### `stateMode`

The `stateMode` parameter determines how `getState()` reports the current state of the group.

| Value   | Behavior                                                          |
| ------- | ----------------------------------------------------------------- |
| `False` | Returns the state calculated by the parent `SensorGroup`.         |
| `True`  | Returns `groupState`, the state explicitly assigned to the group. |
| `None`  | Returns an empty string.                                          |

The distinction between the group state and the actual states of its member controls is important.

`groupState` represents the state most recently assigned to the group. It does not necessarily represent the actual state of every member control, particularly if individual controls fail to change state or are changed independently.

### `setStates`

`setStates` defines the available group states and their associated names.

For example:

```
setStates = {    0: "Off",    1: "On",    2: "Automatic"}
```

If `setStates` is not provided, the constructor determines its value using the following precedence:

1. Use the explicitly supplied `setStates` argument.
2. Otherwise, inherit `setStates` from the first control in `controlList`, if available.
3. Otherwise, use the `states` argument if supplied.
4. Otherwise, use the default mapping:

```
{0: "Off", 1: "On"}
```

Note that the keys of `setStates` define the valid group state values.

## **Methods**

### `getState(missing=None)`

Returns the current state of the control group.

**Parameters**

| Parameter | Type | Default | Description                                            |
| --------- | ---- | ------- | ------------------------------------------------------ |
| `missing` | Any  | `None`  | Passed to the inherited state-handling implementation. |

**Returns**

- If the group represents a remote resource (`self.interface` is set), delegates to `Sensor.getState()`.
- If `stateMode` is `None`, returns an empty string.
- If `stateMode` is `True`, returns `groupState`.
- Otherwise, returns the state reported by `SensorGroup.getState()`.

### `setState(state, wait=False)`

Sets the state of the entire control group.

**Parameters**

| Parameter | Type      | Default  | Description                                                                                                                      |
| --------- | --------- | -------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `state`   | int / Any | Required | Desired group state or state value to apply to the member controls.                                                              |
| `wait`    | bool      | `False`  | Present in the method signature but not used internally. Execution behavior is controlled by the constructor's `wait` attribute. |

**Returns**

- For a remote resource, delegates to `Control.setState()`.
- For a local group, returns `True` after initiating the group state change.

**Behavior**

For a local group:

1. Stores the requested state in `groupState`.
2. Executes `setGroup()` either synchronously or asynchronously, depending on the constructor's `wait` setting.
3. Calls `notify()` to notify listeners of the requested group state.
4. Returns `True`.

When `wait=True` was specified during construction, the method waits for `setGroup()` to finish before returning.

When `wait=False`, `setGroup()` runs in a separate thread, allowing the calling application to continue without waiting for all controls to finish processing.

### `setGroup()`

Applies the current group state to all member controls.

This method iterates through the controls in `sensorList` and determines the appropriate state for each control.

**Behavior**

When `groupState` is an integer:

1. Retrieves the state mapping for the current control from `stateList`.
2. Determines the position of `groupState` in the keys of `setStates`.
3. Uses that position to select the corresponding control state.
4. Calls `setState()` on the individual control.

When `groupState` is not an integer:

\- Passes the group state directly to each member control using `control.setState()`.

**Example**

Given:

```
setStates = {    0: "Off",    1: "On",    2: "Automatic"}controlList = [    (light, [Off, On, Auto]),    (fan,   [Off, Off, On]),    (pump,  [Off, On, Off])]
```

Calling:

```
group.setState(2)
```

Results in:

| Control | State assigned |
| ------- | -------------- |
| light   | Auto           |
| fan     | On             |
| pump    | Off            |

### `stateWasSet(control, state)`

Callback invoked when a member control changes state, provided the group was constructed with `follow=True`.

**Parameters**

| Parameter | Type    | Description                      |
| --------- | ------- | -------------------------------- |
| `control` | Control | The control whose state changed. |
| `state`   | Any     | The new state of that control.   |

**Behavior**

Iterates through all member controls and sets every control other than the one that initiated the callback to the same state.

The other controls are updated with:

```
sensor.setState(state, notify=False)
```

The `notify=False` argument prevents the updates from generating additional notifications.

This provides a simple mechanism for keeping all member controls synchronized.

**Important:** This behavior propagates the same state value to every control. It does not use the individual mappings in `stateList`.

### `notify(state=None)`

Notifies listeners that the control group state has changed.

**Parameters**

| Parameter | Type | Description                             |
| --------- | ---- | --------------------------------------- |
| `state`   | Any  | State associated with the notification. |

Delegates notification handling to `Control.notify()`.

### `dict(expand=False)`

Returns a dictionary representation of the control group suitable for serialization.

**Parameters**

| Parameter | Type | Default | Description                                                                                                      |
| --------- | ---- | ------- | ---------------------------------------------------------------------------------------------------------------- |
| `expand`  | bool | `False` | Accepted for compatibility with the inherited serialization interface. Not used directly by this implementation. |

**Returns**

A dictionary containing the attributes returned by `Control.dict()`, augmented with:

| Attribute     | Description                                                                                                                         |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `stateMode`   | The group's configured state reporting mode.                                                                                        |
| `controlList` | A list of pairs containing each member control's string representation and its corresponding state mapping's string representation. |

### `__repr__()`

Returns a human-readable string representation of the group.

Each member control and its associated state mapping is displayed on a separate line.

Example:

```
(light,  [Off, On, Auto])
(fan,  [Off, Off, On])
(pump,  [Off, On, Off])
```

## **Instance Attributes**

The following attributes are maintained by the class:

| Attribute    | Description                                                                       |
| ------------ | --------------------------------------------------------------------------------- |
| `sensorList` | List of member controls inherited from `SensorGroup`.                             |
| `stateList`  | List of state mappings corresponding to the controls in `sensorList`.             |
| `groupState` | Most recently requested group state. Initialized to `0`.                          |
| `stateMode`  | Determines how `getState()` reports the group state.                              |
| `setStates`  | Dictionary defining the available group states and their names.                   |
| `wait`       | Determines whether group state changes execute synchronously.                     |
| `stateSet`   | Initialized to `None`; may be used by inherited control functionality.            |
| `follow`     | Indicates whether changes to individual controls propagate to the other controls. |

## **Usage Examples**

### **Example 1: Simple On/Off Group**

Create a group containing three controls that all share the same On/Off states.

```
group = ControlGroup(    "All Lights",    [livingRoomLight, kitchenLight, bedroomLight],    wait=True)
```

Turn all lights on:

```
group.setState(On)
```

Turn all lights off:

```
group.setState(Off)
```

### **Example 2: Group with Multiple Configurations**

Create a group with three predefined configurations.

```
setStates = {    0: "All Off",    1: "Living Room",    2: "Evening",    3: "All On"}controlList = [    (livingRoomLight, [Off, On, On, On]),    (kitchenLight,    [Off, Off, On, On]),    (bedroomLight,    [Off, Off, Off, On])]group = ControlGroup(    "Lighting",    controlList,    setStates=setStates,    stateMode=True,    wait=True)
```

Select the Evening configuration:

```
group.setState(2)
```

The resulting states will be:

| Control           | State |
| ----------------- | ----- |
| Living room light | On    |
| Kitchen light     | On    |
| Bedroom light     | Off   |

Retrieve the group state:

```
state = group.getState()
```

Returns:

```
2
```

### **Example 3: Asynchronous Operation**

By default, group state changes execute in a separate thread.

```
group = ControlGroup(    "Lighting",    controlList,    setStates=setStates,    wait=False)group.setState(3)
```

The `setState()` method returns without waiting for all member controls to finish processing.

### **Example 4: Synchronizing Member Controls**

Use `follow=True` to synchronize the controls so that a change to any individual control is propagated to the others.

```
group = ControlGroup(    "Light Group",    [light1, light2, light3],    follow=True)
```

If `light1` changes state, the group callback causes `light2` and `light3` to assume the same state.

## **Implementation Notes and Considerations**

The following details are important when using or maintaining this class.

1. **Group state versus actual control states:** `groupState` records the requested group state. It is not updated automatically when individual controls change, even when `follow=True`.
2. **Integer group states:** Integer states are interpreted as indexes into the ordered keys of `setStates`. The integer value itself is not necessarily the index. For example, if the keys are `{10, 20, 30}`, group state `20` selects the second entry in each control's state mapping.
3. **State mapping lengths:** Each explicitly defined control state list should contain one entry for every group state. The constructor does not validate these lengths.
4. **State mapping order:** The order of the keys in `setStates` determines which entry in each control's state list is selected. Python dictionaries preserve insertion order.
5. **Asynchronous execution:** When `wait=False`, the group state change occurs in a separate thread. Errors occurring during execution may not be propagated to the original caller.
6. **The&#x20;**`wait`**&#x20;method argument:** Although `setState()` accepts a `wait` argument, it does not use it. The constructor's `wait` attribute controls execution behavior.
7. **Follow behavior:** The `follow` option synchronizes member controls using identical state values. It does not maintain the more complex state relationships defined by `stateList`.
8. **Remote resources:** When `interface` is set, `getState()` and `setState()` delegate to the inherited `Sensor` and `Control` implementations rather than performing local group operations.
9. **Input validation:** The implementation assumes that `controlList` contains valid controls, that state mappings are correctly sized, and that integer group states exist in `setStates`.
10. **Notification timing:** For asynchronous operation, `notify()` is called immediately after starting the worker thread. It indicates the requested state, not necessarily successful completion of all control operations.

## **Summary**

`ControlGroup` provides a convenient abstraction for controlling multiple independent controls as a single logical unit. Its primary capabilities are:

- Grouping multiple controls under one name.
- Defining arbitrary combinations of individual control states.
- Selecting predefined group configurations with a single state value.
- Supporting synchronous and asynchronous execution.
- Optionally synchronizing member controls when any one of them changes.
- Supporting state reporting, notifications, and object serialization.

It is particularly useful for implementing coordinated lighting configurations, equipment operating modes, power-management sequences, and other automation systems where multiple controls must operate together.

I can also produce a UML class diagram showing `ControlGroup`, its inherited classes, attributes, methods, and relationships with the individual `Control` objects.
