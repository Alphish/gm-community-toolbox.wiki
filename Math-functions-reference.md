# Euclidean division

## eucmod(dividend,divisor)

[Go to implementation](https://github.com/Alphish/gm-community-toolbox/blob/82c7b26da73ca48486e9c3d280c77bd3d8dc4ad9/Community%20Toolbox/scripts/utils_Math/utils_Math.gml#L8)

Calculates a remainder from the Euclidean division, which is guaranteed to be between 0 (inclusive) and the divisor (exclusive). This contrasts with the built-in `mod` operator that returns negative remainder for negative dividend.

**Parameters:**
- `{Real} dividend` - the number to get the remainder of
- `{Real} divisor` - the number to divide by

**Returns:** `{Real}`

**Example:**
```gml
// whether to move up or down the menu, depending on the keyboard input
var _option_change = (keyboard_check_pressed(vk_up) ? -1 : 0) + (keyboard_check_pressed(vk_down) ? 1 : 0);

// with eucmod, the option will "wrap around" between the first/last menu options
option_index = eucmod(option_index + _option_change, options_count);
current_option = menu_options[option_index];
```

## eucdiv(dividend,divisor)

[Go to implementation](https://github.com/Alphish/gm-community-toolbox/blob/82c7b26da73ca48486e9c3d280c77bd3d8dc4ad9/Community%20Toolbox/scripts/utils_Math/utils_Math.gml#L24)

Calculates a quotient of the Euclidian division. Together with the Euclidean division remainder - calculated via `eucmod(...)` - it always meets the condition of `dividend = divisor * quotient + remainder`. It behaves differently from the built-in `div` operator, especially when dividing a negative dividend by a positive divisor.

**Parameters:**
- `{Real} dividend` - the number to be divided
- `{Real} divisor` - the number to divide by

**Returns:** `{Real}`

**Example:**
```gml
// in some grid manager object
// get the currently hovered grid cell, including cells with negative coordinates
hover_x = eucdiv(mouse_x - x, cell_size);
hover_y = eucdiv(mouse_y - y, cell_size);
```

# Reaching target values

## lerp_angle(from,to,amount)

[Go to implementation](https://github.com/Alphish/gm-community-toolbox/blob/82c7b26da73ca48486e9c3d280c77bd3d8dc4ad9/Community%20Toolbox/scripts/utils_Math/utils_Math.gml#L40)

Calculates the angle interpolated between a starting and destination angle for the given fraction amount. For example, given a starting angle of 40, a destination angle of 90 and an amount of 0.20 (i.e. 20%), it will return the angle of 50.

Between the clockwise and counter-clockwise arc between the starting and destination angles, it will always interpolate along the shorter arc. The returned angle is always between 0 (inclusive) and 360 (exclusive).

**Parameters:**
- `{Real} from` - the starting angle to interpolate from
- `{Real} to` - the destination angle to interpolate towards
- `{Real} amount` - the amount to interpolate between the angles

**Returns:** `{Real}` (a value between 0 and 360)

**Example:**
```gml
// rotating towards the player
if (instance_exists(obj_Player)) {
    var _target_angle = point_direction(x, y, obj_Player.x, obj_Player.y);
    image_angle = lerp_angle(image_angle, _target_angle, 0.1);
}
```

## approach(current,target,[step])

[Go to implementation](https://github.com/Alphish/gm-community-toolbox/blob/82c7b26da73ca48486e9c3d280c77bd3d8dc4ad9/Community%20Toolbox/scripts/utils_Math/utils_Math.gml#L51)

Calculates the value closer to the target value by a fixed step (1 by default). If the target is within a step's distance, returns the target. If a negative step value is given, the value will move away from the target instead.

**Parameters:**
- `{Real} current` - the current value
- `{Real} target` - the target value
- `{Real} step` - the step to approach the value by (1 by default)

**Returns:** `{Real}`

**Example:**
```gml
// processing the gun cooldown
cooldown = approach(cooldown, 0, reload_speed);

if (cooldown == 0 && mouse_check_button_pressed(mb_left)) {
    // shoot
}
```

## approach_angle(current,target,[step])

[Go to implementation](https://github.com/Alphish/gm-community-toolbox/blob/82c7b26da73ca48486e9c3d280c77bd3d8dc4ad9/Community%20Toolbox/scripts/utils_Math/utils_Math.gml#L68)

Calculates an angle closer to the target value by a fixed step (1 degree by default). If the target is within a step's distance, returns the target. If a negative step value is given, the angle will move away from the target angle towards the opposite angle instead.

Between the clockwise and counter-clockwise arc between the current and target angles, it will always approach along the shorter arc. The returned angle is always between 0 (inclusive) and 360 (exclusive).

**Parameters:**
- `{Real} current` - the current angle
- `{Real} target` - the target angle
- `{Real} step` - the step to approach the angle by (1 by default)

**Returns:** `{Real}` (a value between 0 and 360)

**Example:**
```gml
// rotating towards the player up to 5 degrees at a time
if (instance_exists(obj_Player)) {
    var _target_angle = point_direction(x, y, obj_Player.x, obj_Player.y);
    image_angle = approach_angle(image_angle, _target_angle, 5);
}
```

# Linear interpolation

## unlerp(from,to,value)

[Go to implementation](https://github.com/Alphish/gm-community-toolbox/blob/82c7b26da73ca48486e9c3d280c77bd3d8dc4ad9/Community%20Toolbox/scripts/utils_Math/utils_Math.gml#L96)

Calculates the interpolation amount such that `lerp(from, to, amount)` equals the given value. For example, given a range from 100 do 200 and a value of 120, it will return the amount of 0.20 (or 20%).

The range may be inverted (e.g. it may go from 200 to 100). The range must have a non-zero width (i.e. `from` and `to` must not be equal), or else an exception will be thrown.

**Parameters:**
- `{Real} from` - the first value
- `{Real} to` - the second value
- `{Real} value` - the interpolated value to get the corresponding amount of

**Returns:** `{Real}`

**Example:**
```gml
var _progress_amount = unlerp(last_checkpoint_distance, next_checkpoint_distance, distance_traveled);
draw_text(x, y, string(_progress_amount * 100) + "%");
```

## relerp(oldfrom,oldto,oldvalue,newfrom,newto)

[Go to implementation](https://github.com/Alphish/gm-community-toolbox/blob/82c7b26da73ca48486e9c3d280c77bd3d8dc4ad9/Community%20Toolbox/scripts/utils_Math/utils_Math.gml#L111)

Given an interpolated value in the old range (`oldfrom`, `oldto`), calculates its corresponding value in the new range (`newfrom`, `newto`). For example, given an old range from 100 to 200, a new range from -10 and 10 and an old value of 120, it will return the re-interpolated value of -6 (which is 20% way between the range start and the range end).

The ranges may be inverted (e.g. the old range may go from 200 to 100). The old range must have a non-zero width, or else an exception will be thrown. The new range can be zero-width; in such case, the re-interpolated value will be same as the new range ends.

**Parameters:**
- `{Real} oldfrom` - the old range's first value
- `{Real} oldto` - the old range's second value
- `{Real} oldvalue` - the value to re-interpolate
- `{Real} newfrom` - the new range's first value
- `{Real} newto` - the new range's second value

**Returns:** `{Real}`

**Example:**
```gml
// in a volume slider object
var _slider_left = x;
var _slider_right = x + width;
var _slider_position = clamp(_slider_left, _slider_right, mouse_x);
global.bgm_volume = round(relerp(_slider_left, _slider_right, _slider_position, 0, MAX_BGM_VOLUME));
```