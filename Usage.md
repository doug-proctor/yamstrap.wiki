#Navigation

###Navbar

`navbar|responsive: link 1|destination, link 2|destination, link 3|destination,...`

Options:

- responsive: navigation collapses at mobile breakpoint
- destination: the page that the nav item will link to. Must match a page that exists for the current project. 

#Structure

###Jumbotron

`jumbo: display text`

Options:

- None.

###Row

`row:`

_Must be followed by a `box:` element (see next section)_

###Box

`box|width|border|center:`

_Must be indented two spaces deeper than it's parent. It's parent must be a `row:`_

Options:

- width: <100, 75, 66, 50, 33, 25> Percentage width of the box.
- border: applies a border to the box.
- center: center-align everything in the box

###tabs

Parent: `tabs:`
Children: '-  tab:

`tab:`s must contain an indented `box:` of content

Example:

```
- tabs:
  - tab: Tab 1
    - paragraph: This is the content for the first tab
  - tab: Tab 2
    - paragraph: This is the content for the second tab
  - tab: Tab 3
    - paragraph: This is the content for the third tab
```

###Line

`line: thin`

Options:

- None

###Spacing

`spacing: <size>`

Creates blank vertical spacing. Options:

- size: <tiny, small, medium, large, huge>

#Typography

###Heading

`heading|center: display text`

Options:

- center: center-aligns the display text

###Subheading

`subheading|center: display text`

Options:

- center: center-aligns the display text

###Paragraph

`p|center|lead|bold: display text`

Options:

- center: center-aligns the display text
- lead: a larger font-size for lead-in paragraphs
- bold: emboldens the text

###Link

`link|center: display text|destination`

Options:

- center: center-aligns the display text
- destination: the page that the link will link to. Must match a page that exists for the current project. 

###Button

`button|<style>|right: display text|destination`

Options:

- style: <primary, success, info, warning, danger>: applies the theme's styling 
- right: positions the button against the right side of its container
- destination: the page that the button will link to. Must match a page that exists for the current project. 

#Forms

###Form

`form|inline:`

Options:

- inline: creates an inline form. Label text will be used for placeholders instead (labels will not be shown)

Example:

```
- form|inline:
  - textfield: Username
  - passwordfield: Password
  - submit: Log in
```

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

`submit|<style>|right: display text|destination`

Options:

- style: <primary, success, info, warning, danger>: applies the theme's styling 
- right: positions the button against the right side of its container
- destination: the page that the button will link to. Must match a page that exists for the current project. 

#Misc

###message

`message|<type>|center: display text`

Options:

- type: <info, success, warning, danger>
- center: center-aligns the display text

###image

`image: text label`

Options:

- text label (optional): Replaces the image icon with the specified text label

###circle

`circle|<size>|<icon>: text label`

Options:

- size: <tiny, small, medium, large, huge> the size of the circle
- icon: <facebook, twitter, youtube, googleplus, instagram>
- text label (optional): The text to display inside the circle 

