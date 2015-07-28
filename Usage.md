##Structure

###Jumbotron

`jumbo: display text`

Options:

- None.

###Row

`row:`

_Must be followed by a `box:` element (see next section)_

###Box

`box|width|border:`

_Must be indented two spaces deeper than it's parent. It's parent must be a `row:`_

Options:

- width: <100, 75, 66, 50, 33, 25> Percentage width of the box.
- border: applies a border to the box.

###Line

`line: thin`

Options:

- None

##Typography

###Heading

`heading|center: display text`

Options:

- center: center-aligns the display text

###Subheading

`subheading|center: display text`

Options:

- center: center-aligns the display text

###Paragraph

`p|center|lead: display text`

Options:

- center: center-aligns the display text
- lead: a larger font-size for lead-in paragraphs

###Link

`link|center: display text|destination`

Options:

- center: center-aligns the display text

###Button

`button|primary|secondary|right: display text`

Options:

- primary: applies the theme's styling for primary buttons
- secondary: applies the theme's styling for secondary buttons 
- right: positions the button against the right side of its container

##Forms

###Text field

`textfield|error: label text|error message text`

Options:

- error: show the field in validation error mode
- error message text: the validation error message text

###Password field

`passwordfield|error: label text|error message text`

Options:

- error: show the field in validation error mode
- error message text: the validation error message text

###Checkbox field

`checkbox|checked|error: label text|error message text`

Options:

- checked: whether the checkbox is pre-checked
- error: show the field in validation error mode
- error message text: the validation error message text

###Radio button field

`radiobutton|selected|error: label text|error message text`

Options:

- selected: whether the radio button is pre-selected
- error: show the field in validation error mode
- error message text: the validation error message text

###Submit button

_See button_







