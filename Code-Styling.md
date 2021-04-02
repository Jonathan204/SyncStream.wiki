## Code Styling
### Components without children:  
`<Component />`, no component without a child component should look like `<Component></Component>`

### Component Naming:
Should be capitalized for every component like `<Component />` not `<component />`
Similarly the folder holding the component should have the same name and be capitalized so for example  
&nbsp;&nbsp;&nbsp;&nbsp;src/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-Component/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--Component.js

### Using State in render()
Instead of having this.state.x used throughout the components render() function, at the beginning we use:  
const { x } = this.state, this will make the code look cleaner by removing repeated this.state.x everywhere

### Variable Naming
All state or props variables should be in camelCase naming format  
**NOTE: We exempt Spotify API data from this formatting to keep it easier to work with (eg. progress_ms, is_playing, etc.)**


