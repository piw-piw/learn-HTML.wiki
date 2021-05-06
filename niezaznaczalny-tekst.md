# Jak zrobić tekst, którego nie można zaznaczyć?

`-webkit-user-select: none;` Safari

`-ms-user-select: none;` IE 10 i IE 11

`user-select: none;` Standardowa składnia

#### CSS
`body {
  user-select: none;
}`

Na przykład w obiekcie body (czyli właściwie cała strona) wpisaliśmy, że użytkownik nie może zaznaczać w zasadzie niczego.