##### Dropdown view in questionnaire ( pre and post audience ) is used to show `Select`, `Likert` elements

##### Using these mention resource(s) an integration can change the view according to their design spec

* Dropdown component is composed of the following four `style` components. 

  * `NinchatTheme.Questionnaire.Dropdown`
  * `NinchatTheme.Questionnaire.Dropdown.Image` 
  * `NinchatTheme.Questionnaire.Dropdown.Selected`
  * `NinchatTheme.Questionnaire.Dropdown.Image.Selected`

* Or we can use part of the style components to change partial view components

  * **Background**. Background of dropdown view. An Android `drawable` resource. 

    * When not selected
      * `ninchat_questionnaire_dropdown`
    * When selected
      * `ninchat_questionnaire_dropdown_selected`

  * **Text color**. An android color resource

    * When not selected
      * `ninchat_color_questionnaire_dropdown`
    * When selected
      * `ninchat_color_questionnaire_dropdown_selected`

  * **Icon**. A caret icon on the left side of the drop-down view. It uses a `drawable` resource as the `android:src` element

    * `ninchat_questionnaire_dropdown_image`

    