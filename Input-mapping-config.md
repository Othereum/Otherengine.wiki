Config/Input.json

```jsonc
{
    "ActionMap": { // For key presses and releases
        "Flash": [ // Action name
            {
                "Code": "Keycode.F", // "Code": "<type>.<code>"
                "Mods": ["Shift"] // Optional. Keys to should be pressed together.
            }
        ]
    },
    "AxisMap": { // For inputs that have a continuous range
        "LookUp": [
            {
                "Code": "MouseAxis.Y",
                "Scale": 1.0
            }
        ],
        "MoveForward": [
            {
                "Code": "Keycode.W",
                "Scale": 1.0
            },
            { // Can have multiple input codes
                "Code": "Keycode.S",
                "Scale": -1.0
            }
        ]
        // ...
    },
    "AxisConfig": {
        "CtrlAxis.leftx": {
            "DeadZone": 0.25,
            "Sensitivity": 1.0
        },
        // ...
    }
}
```

And you can bind like this:

```cpp
auto& input = AddComponent<InputComponent>();
input.BindAxis(u8"MoveForward", [this](Float f) { MoveForward(f); });
input.BindAxis(u8"LookUp", [this](Float f) { LookUp(f); });
input.BindAction(u8"Flash", /*pressed=*/true, [this]()
{
    light_.IsActive() ? light_.Deactivate() : light_.Activate();
});
// ...
```