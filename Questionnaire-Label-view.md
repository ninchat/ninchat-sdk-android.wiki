##### Label field in questionnaire ( pre and post audience ). Label is used along with all questionnaire element. For example, with text area, input, select, etc

##### Using these mention resource(s) an integration can change the view according to their design spec

* Label field component is compose of following three `style` components. 

  * `NinchatTheme.Questionnaire.Label`
  * `NinchatTheme.Questionnaire.Label.Disabled` 
  * `NinchatTheme.Questionnaire.Label.Error`

* Or we can use part of the style components to change partial view components

  * **Background**. An android `drawable` resource

    * Default background and enabled/focused
      * `ninchat_questionnaire_label`
    * When disabled
      * `ninchat_questionnaire_label_disabled`

  * **Text Color**. It uses a `color` resource

    * Default color
      * `ninchat_color_questionnaire_label_text`

    * When it is disabled
      * `ninchat_color_questionnaire_label_text_disabled`
    * When there is an error
      * `ninchat_color_questionnaire_label_text_error`

  * **Text size**. An Android `dimen` resource. SDK use `17sp` as the default value

    * `ninchat_questionnaire_label_text_size` 