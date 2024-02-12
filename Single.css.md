## Flex

![Flex witdth](wiki-img/flex-width.png)

```css
.section-single section a {
    flex-basis: 320px;
    flex-shrink: 0;
}
```

Ik heb een carousel van gerechten. Ik kreeg niet de juiste width. Ik had eerst: width: 320px. Maar dat deed hij niet. Karenza van mijn team zei anders of ik gewoon een pading-right kon doen, maar ik vond dat niet nette code om dat te doen. Toen kwam Sanne en die zei dat ik flex-basis kon doen als width. En flex-shrink is voor om te zeggen dat het element mag verkleinen ten opzichte van hun echte grootte. 0 betekent dat het element niet mag krimpen.

