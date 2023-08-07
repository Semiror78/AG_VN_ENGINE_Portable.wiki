`dialog(Id, 'name', 'text')` 

`choice(Id, choice_var, 'text1', 'text2')`


* ID - number screen dialog
* Choice_var - id choice (0 - first choice, 1 - second choice, 2...3...4..)
+ Example:
```
dialog(1, 'Elon', 'Hi Bill')
dialog(2, 'Bill', 'Hi Elon SUSk')
choice(3, 0, 'choice 1', 'choice 2')
```