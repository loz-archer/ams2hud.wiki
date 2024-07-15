The joysticks used on the Moza wheels are very sensitive. Because of this I'd actually prefer it if they were proper d-pad directional inputs rather than pseudo analogue joysticks.

When mid-race and I need to change car settings or configure a pit stop in a hurry, rather than precise up/down movements I find the joystick changing values with left/right (and vice versa). This only adds more distraction from the cars I'm racing and the circuit. The worst case scenario, I accidentally select 'Swap Driver' by mistake and AI takes over after a pit stop. Nightmare.

Ideally Moza pit house would have an option to ignore diagonal presses of the sticks... but it doesn't. So I've found a workaround with the excellent [Joy2Key](https://joytokey.net/en/).

---

1. **Configure AMS2 (or whatever game it is) to use WADS for the in-game MFD.**
2. **Configure Joy2Key to use WADS for the corresponding joystick buttons.**  
   * ***Note:** In Moza pit house you can tell the wheel to use buttons or d-pad, all this does it output different button hardware numbers. It doesn't fix the issue of sensitive joysticks causing unwanted diagonal key presses.*
   * Make a note of the Button Numbers that correspond to the sticks on your wheel. In my instance they are `5,6,7,8` for `up,right,down,left`.

![joy2key-1](https://github.com/user-attachments/assets/e7c69325-c76d-4b34-9755-b0875201cb0a)

3. **Configure Joy2Key options to use more buttons on your wheel than you actually have**   
*You can use these additional virtual buttons to do some magic things. Here we'll be using them to dump the diagonal key presses.*
   * Change the `number of buttons to configure` to `128`. This is way more than required.
   * You may need to hit refresh after changing the number of buttons to wake up the amount of buttons now available.  
   * Check the device tab to see if the amount of buttons is now 128

![joy2key-options](https://github.com/user-attachments/assets/cd6b7b69-779a-43b7-9cd1-4e374f1b30b9)

4. **Configure Joy2Key options button mapping**   
   * On the options tab, click 'Button Mapping' and scroll to the bottom of the list that pops up. Let's edit `Button 116`.  
   * Change the first select drop down to match the up button of the joystick. In my instance that is `Button 5`.
   * Now for the second dropdown select box, select the button that corresponds to the right button of the joystick. In my instance this is `Button 6`.
   * Click `OK` to save this button alias mapping.

![joy2key-button-alias](https://github.com/user-attachments/assets/64c3efab-5993-4c77-ba25-0983f4a9e58b)

5. **Now go back to the device tab.**
   * You should now see the up and right for the joystick work as expected but you can't make them both press/highlight at the same time, as a diagonal.
   * Scroll to the bottom of the buttons list in the device tab. Now press the diagonal up/right as above and see Button 116 highlight. Success!
   * Leave the function of this button to `none` so it simply swallows up the input.
   * Now do the rest of the diagonal directions.

![joy2key-2](https://github.com/user-attachments/assets/c52d2863-c295-4397-a288-117f9b565d0d)

This should now prevent the over sensitive inputs whilst racing.
