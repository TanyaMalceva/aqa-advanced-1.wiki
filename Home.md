13. Selectors & Testing Approaches (HW)
1. Select the first <h2> element:
//h2[1]   -  XPath
body h2:first-of-type   -  CSS
2. Select all list items under the <ul> element with the id "fruits":
//ul[@id="fruits"]  -  XPath
ul#fruits  -  CSS
3. Select the second <span> element with the class "color" under the <div> with the id "colors"
//div/span[2]  -  XPath
div#colors > span:nth-of-type(2)  - CSS
4. Select the cell with age of the student named "Alice"
//table//tr[3]//td[2]  -  XPath
table>tbody>tr:nth-of-type(3)>td:nth-of-type(2) - CSS
