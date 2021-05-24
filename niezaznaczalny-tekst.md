# Jak zrobić tekst, którego nie można zaznaczyć?

`-webkit-user-select: none;` Safari  
`-ms-user-select: none;` IE 10 i IE 11  
`user-select: none;` Standardowa składnia  
## Użycie
### CSS
`body {
  user-select: none;
}`

### JavaScript
`object.style.userSelect="none"`

## Tabela
|Informacja|Dane|
|-:|:-|
| **Domyślna wartość:** | auto |
| **Dziedziczny:** | nie |
| **Animowalny:** | nie |
| **Wersja:** | CSS3 |
| **Składnia JavaScript:** | object.style.userSelect="none" |