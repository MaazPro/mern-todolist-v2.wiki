- Line 1 - 4: Resetting default margin and padding for all elements.
- Line 5: Styling for the body
- Line 6: Setting margin to 0.
- Line 7:Common system fonts
- Line 8: Improves font rendering on Webkit browsers.
- Line 9: Improves font rendering on macOS. 
- Line 14: Container styling.
- Line 15: Maximum width of the container.
- Line 16: Center the container horizontally.
- Line 17: Padding on the sides of the container.
- Line 20: Styling for heading level 1.
- Line 21: Top margin for h1.
- Line 22: Center align the text.
- Line 25: Styling for a section with class "top".
- Line 26: Top margin.
- Line 27: Display as flex container.
- Line 28: Spacing between flex items.
- Line 29: Center align flex items horizontally.
- Line 32: Styling for input elements
- Line 33: No border.
- Line 34: No outline.
- Line 35: Width of the input.
- Line 36: Padding inside the input.
- Line 37: Bottom border with black color.
- Line 40: Styling for elements with class "add".
- Line 41:  Background color.
- Line 42: Text color.
- Line 43: Padding.
- Line 44: Cursor on hover.
- Line 47: Styling for todo items.
- Line 48: Relative positioning.
- Line 49: Top margin.
- Line 50: Background color.
- Line 51: Text color.
- Line 52: Padding.
- Line 53: Border radius.
- Line 56: Styling for icons within todo items 
- Line 57: Absolute positioning.
- Line 58: Position from top.
- Line 59: Center horizontally.
- Line 60: Position from right.
- Line 61: Display as flex container.
- Line 62: Spacing between flex items.
- Line 65: Styling for individual icons
- Line 66: Cursor on hover 
- Line 67: Font size

```css
1 *{
2  margin: 0;
3  padding: 0;
4 }
5 body {
6  margin: 0;
7  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
8    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
9    sans-serif;
10  -webkit-font-smoothing: antialiased;
11  -moz-osx-font-smoothing: grayscale;
12 }
13
14 .container{
15  max-width: 600px;
16  margin: auto;
17  padding: 0 1rem;
18 }
19
20 h1{
21  margin-top: 1rem;
22  text-align: center;
23 }
24
25 .top{
26  margin-top: 1rem;
27  display: flex;
28  gap: 1rem;
29  justify-content: center;
30 }
31
32 input{
33  border: none;
34  outline: none;
35  width: 400px;
36  padding: 0 0.5rem;
37  border-bottom: 1px solid #000;
38 }
39
40 .add{
41  background-color: #000;
42  color: #fff;
43  padding: 0.5rem 1.5rem;
44  cursor: pointer;
45 }
46
47 .todo{
48  position: relative;
49  margin-top: 1rem;
50  background-color: #000;
51  color: #fff;
52  padding: 1.5rem 3rem;
53  border-radius: 5px;
54 }
55
56 .icons{
57  position: absolute;
58  top: 50%;
59  transform: translate(-50%);
60  right: 20px;
61  display: flex;
62  gap: 0.5rem;
63 }
64
65 .icon{
66  cursor: pointer;
67  font-size: 20px;
68 }
```