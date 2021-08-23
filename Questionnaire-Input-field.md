##### Input and text area view in the questionnaire ( pre and post audience ). Questionnaire support input and multiline input field. 

##### Using these mention resource(s) an integration can change the view according to their design spec

* Input field component is composed of the following three `style` components. 

  * `NinchatTheme.Questionnaire.InputText`
  * `NinchatTheme.Questionnaire.InputText.Focus` 
  * `NinchatTheme.Questionnaire.InputText.Error`

* Or we can use part of the style components to change partial view components

  * **Background**. An android `drawable` resource

    * Default background and when not selected
      * `ninchat_questionnaire_input_text`
    * When input field is focused
      * `ninchat_questionnaire_input_text_focus`
    * When there is an error
      * `ninchat_questionnaire_input_text_error`

  * **Text Color**. It uses a `color` resource

    * Default color
      * `ninchat_color_questionnaire_input_text`

    * When it is focused
      * `ninchat_color_questionnaire_input_text_focus`
    * When there is an error
      * `ninchat_color_questionnaire_input_text_error`
    * Input text field placeholder text color
      * `ninchat_color_questionnaire_input_text_placeholder`

  * Placeholder text. Can be set from siteconfig. Or, you can set this string resource as default placeholder value

    * `ninchat_questionnaire_input_text_placeholder`