#####  Multiple select buttons are users to show UI actions in the chat view.  Using these mention resource(s), an integration can change the view according to their design spec

 A multiple choise options can have two state.

- Selected 
- Not selected

  

Multiple select components is composed of the following four `style` components.

- `NinchatTheme.MultiChoice` - When options are not selected
- `NinchatTheme.MultiChoice.Selected` - When options are selected

Or we can use part of the style components to change partial view components

- **Background**. An android `drawable` resource
  - When not selected
    - `ninchat_ui_compose_select_button`
  - When selected
    - `ninchat_ui_compose_select_button_selected`
- **Text Color**. It uses a `color` resource
  - When not selected
    - `ninchat_color_ui_compose_select_text`
  - When selected
    - `ninchat_color_ui_compose_select_selected_text`