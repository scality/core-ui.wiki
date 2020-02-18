Please upgrade the version and mention all the Breaking Changes here:

Version: 0.2.0 => 0.3.0  
**Navbar**:

Before:

```
const applications = [
  { label: "Hyperdrive UI", onClick: action("Hyperdrive UI clicked") }
];

const help = [
  { label: "About", onClick: action("About clicked") },
  { label: "Documentation", onClick: action("Documentation clicked") },
  { label: "Onboarding", onClick: action("Onboarding clicked") }
];

const user = {
  name: "Carlito",
  actions: [{ label: "Log out", onClick: action("Logout clicked") }]
};

const languages = [
  {
    label: "Français",
    name: "FR",
    onClick: action("French selected"),
    selected: false
  },
  {
    label: "English",
    name: "EN",
    onClick: action("English selected"),
    selected: true
  }
];
<Navbar
  onToggleClick={action("toggle clicked")}
  toggleVisible={true}
  productName={"Hardware UI"}
  languages={languages}
  applications={applications}
  help={help}
  user={user}
  tabs={tabs}
/>

```

After: toggleVisible, languages, applications, help, user are removed. `switching languages` should be implemented on the client side now.

```
const rightActions = [
  {
    type: "dropdown",
    text: "FR",
    icon: <i className="fas fa-globe" />,
    items: [
      {
        label: "English",
        name: "EN",
        onClick: action("English selected")
      }
    ]
  },
  {
    type: "dropdown",
    icon: <i className="fas fa-th" />,
    items: [
      { label: "Hyperdrive UI", onClick: action("Hyperdrive UI clicked") }
    ]
  },
  {
    type: "dropdown",
    icon: <i className="fas fa-question-circle" />,
    items: [
      { label: "About", onClick: action("About clicked") },
      { label: "Documentation", onClick: action("Documentation clicked") },
      { label: "Onboarding", onClick: action("Onboarding clicked") }
    ]
  },
  {
    type: "button",
    icon: <i className="fas fa-sun" />,
    onClick: action("Theme toggle clicked")
  },
  {
    type: "dropdown",
    text: "Carlito",
    icon: <i className="fas fa-user" />,
    items: [{ label: "Log out", onClick: action("Logout clicked") }]
  }
];
 
<Navbar
  onToggleClick={action("toggle clicked")}
  productName={"Hardware UI"}
  rightActions={rightActions}
  tabs={tabs}
/>
```

Version: 0.3.0 => 0.4.0  
**Theme**:
