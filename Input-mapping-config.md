Config/Input.json

```jsonc
{
    "ActionMap": { // For key presses and releases
        "Flash": [ // Action name
            {
                "Code": "F",
                "Type": "Keycode", // Keycode, MouseBtn, CtrlBtn, MouseAxis, CtrlAxis
                "Mods": ["Shift"] // Optional. Keys to shoud be pressed together. Shift, Ctrl, Alt
            }
        ]
    },
    "AxisMap": { // For inputs that have a continuous range
        "LookUp": [
            {
                "Code": "Y",
                "Scale": 1.0,
                "Type": "MouseAxis"
            }
        ],
        "MoveForward": [
            {
                "Code": "W",
                "Scale": 1.0,
                "Type": "Keycode"
            },
            { // Can have multiple input codes
                "Code": "S",
                "Scale": -1.0,
                "Type": "Keycode"
            }
        ]
        // ...
    }
}
```

And you can bind like this:

```cpp
auto& input = AddComponent<InputComponent>();
input.BindAxis(u8"MoveForward", [this](Float f) { MoveForward(f); });
input.BindAxis(u8"LookUp", [this](Float f) { LookUp(f); });
input.BindAction(u8"Flash", InputEvent::kPress, [this]()
{
    light_.IsActive() ? light_.Deactivate() : light_.Activate();
});
// ...
```