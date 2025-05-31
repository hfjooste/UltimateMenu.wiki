The input, theme and menus can be set up in the project settings. Open the project settings and scroll down until you see the Ultimate Menu section on the left

## Input
Ultimate Menu uses Enhanced Input to handle keyboard/controller input. The plugin includes all the Input Mappings and Input Actions needed. These can be found in <code>Plugins > Ultimate Menu Content > Input</code> in your Content Browser. If you haven't set up Enhanced Input in your project or not sure how to create your own Input Actions/Mapping, check out the <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/enhanced-input-in-unreal-engine">official documentation</a>.<br/>

The follow input is available in the project, but can be changed by creating your own Input Actions/Mapping:
<table>
    <tr>
        <th>Input</th>
        <th>Action</th>
        <th>Keys</th>
    </tr>
    <tr>
        <td>Navigate Up</td>
        <td><code>IA_UltimateMenu_NavigateUp</code></td>
        <td>
            <ul>
                <li>W</li>
                <li>Up Arrow</li>
                <li>Gamepad D-pad Up</li>
                <li>Gamepad Left Thumbstick Up</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Navigate Down</td>
        <td><code>IA_UltimateMenu_NavigateDown</code></td>
        <td>
            <ul>
                <li>S</li>
                <li>Down Arrow</li>
                <li>Gamepad D-pad Down</li>
                <li>Gamepad Left Thumbstick Down</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Navigate Left</td>
        <td><code>IA_UltimateMenu_NavigateLeft</code></td>
        <td>
            <ul>
                <li>A</li>
                <li>Left Arrow</li>
                <li>Gamepad D-pad Left</li>
                <li>Gamepad Left Thumbstick Left</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Navigate Right</td>
        <td><code>IA_UltimateMenu_NavigateRight</code></td>
        <td>
            <ul>
                <li>D</li>
                <li>Right Arrow</li>
                <li>Gamepad D-pad Right</li>
                <li>Gamepad Left Thumbstick Right</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Tab Left</td>
        <td><code>IA_UltimateMenu_TabLeft</code></td>
        <td>
            <ul>
                <li>Q</li>
                <li>Gamepad Left Shoulder</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Tab Right</td>
        <td><code>IA_UltimateMenu_TabRight</code></td>
        <td>
            <ul>
                <li>E</li>
                <li>Gamepad Right Shoulder</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Select</td>
        <td><code>IA_UltimateMenu_Select</code></td>
        <td>
            <ul>
                <li>Enter</li>
                <li>Space Bar</li>
                <li>Gamepad Face Button Bottom</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Back</td>
        <td><code>IA_UltimateMenu_Back</code></td>
        <td>
            <ul>
                <li>Escape</li>
                <li>Backspace</li>
                <li>Gamepad Face Button Right</li>
            </ul>
        </td>
    </tr>
</table>

## Theme
The theme used by your menu is also specified in the project settings. This file contains all the colors, layouts and appearance of every menu in your project. This is kept separate from the actual menu config to allow you to swap out themes without having to recreate any menus

## Menus
The list of menus is also specified in the project settings. This file contains the actual menu items and behaviours for each menu