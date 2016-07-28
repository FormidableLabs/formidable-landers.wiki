Add `formidable-landers` as a dependency.
```
npm install formidable-landers --save
```

Import the desired components and any variables/settings if available.
```jsx
import { Header, Footer } from "formidable-landers";
```
```jsx
import { VictorySettings, VictoryTheme, Header, Footer } from "formidable-landers";
```

Both the `<Header />` and `<Footer />` components can be dropped in as is or be customized. The default background colors are sandy, so I recommend adding a `background` prop at minimum.
```jsx
<Header background="#242121" />
<Footer background="#242121" />
```

All the available customizations:
```jsx
<Header
  background={VictorySettings.palestSand}
  styleOverrides={{
    display: "block"
  }}
  linkStyles={{
    color: "#c43a31",
    ":hover": {
      color: "#e58c7d"
    }
  }}>
  Looking to level up your team?
</Header>
```

```jsx
<Footer
  background={VictorySettings.palestSand}
  styleOverrides={{
    display: "block"
  }}
  linkStyles={{
    color: "#c43a31",
    ":hover": {
      color: "#e58c7d"
    }
  }}
  footerLogo="img/logo.svg">
  Please press [ space ] to continue.
</Footer>
```