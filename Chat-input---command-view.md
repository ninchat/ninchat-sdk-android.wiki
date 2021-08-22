##### Ninchat command view or chat input view is where user will write their chat messages. Using these mention resource(s), an integration can change the view according to their design spec

* Chat input / command view is using the following style. We can extend or override the following style component and have our custom view. It is an android  `style` resource
  * `NinchatTheme.Backlog.CommandView`
* Or we can use part of the style components to change partial view components
  * Change the background. It is an android `drawable`  resource
    * `ninchat_chat_command_input_text`
    * Background color
      * `ninchat_color_chat_command_input_background`
    * Border color 
      * `ninchat_color_chat_command_input_border`
  * Change the input text color. It is an android `color`  resource
    * `ninchat_color_chat_command_input_text`
  * Change the placeholder text color.  It is an android `color`  resource
    * `ninchat_color_chat_command_input_text_placeholder`
  * Ninchat SDK use a default placeholder. If we want to override the placeholder text we can also do it by overriding the following resources.  It is an android `string`  resource
    * `ninchat_chat_command_input_text_placeholder_string`
   