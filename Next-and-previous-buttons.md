##### Next and previous buttons are used in the questionnaire element to navigate between questionnaire items. Using these mention resource(s), an integration can change the view according to their design spec 

*For the next or previous button we can either use the text button or the image button.* 

- Components are composed of the following style components
  - `NinchatTheme.Button.Previous`
  - `NinchatTheme.Button.Next`
- Or we can use part of the style components to change partial view components
  - Previous button
    - **Background**. Background of button view. An Android `drawable` resource.
      - `ninchat_chat_secondary_button`
    - **Text color**. An android `color` resource
      - `ninchat_color_button_secondary_text`
    - **Image button**. If we want to place image button instead of text button
      - **Icon**. A  icon for previous button. It uses a `drawable` resource as the  `android:src` element
        - `ninchat_icon_back`
  - Next button
    - **Background**. Background of button view. An Android `drawable` resource.
      - `ninchat_chat_primary_button`
    - **Text color**. An android `color` resource
      - `ninchat_color_button_primary_text`
    - **Image button**. If we want to place image button instead of text button
      - **Icon**. A  icon for next button. It uses a `drawable` resource as the  `android:src` element
        - `ninchat_icon_next`

