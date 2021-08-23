##### Text view in questionnaire ( pre and post audience ) is used to show text/stories/contents in questionnaire feature. It supports hypertext markup languages as well.

##### Using these mention resource(s) an integration can change the view according to their design spec

* Text view uses two root style components. 

  * When the view is enabled
    * `NinchatTheme.Questionnaire.TextView` 
  * When the view is disabled
    *  `NinchatTheme.Questionnaire.TextView.Disabled`

* Or we can use part of the style components to change partial view components

  * **Background**. Background of the text view. An Android `drawable` resource. Both extend `ninchat_chat_questionnaire_background`  `drawable` resource by default from SDK

    * When enabled
      * `ninchat_questionnaire_textview`
    * When disabled
      * `ninchat_questionnaire_textview_disabled`

  * **Text color**. An android color resource

    * When enabled
      * `ninchat_color_questionnaire_textview_text`
    * When disabled
      * `ninchat_color_questionnaire_textview_text_disabled`

  * **Text size**. And android `dimen` resource. It extends `ninchat_text_size` resources, which is by default `16sp` from SDK.

    * `ninchat_questionnaire_textview_text_size`

    