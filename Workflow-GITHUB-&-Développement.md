
## Workflow GITHUB 


![image](https://github.com/Zertyr/BadProjectAI/assets/14902820/b88112d6-44ba-48ad-a58f-708731783ff7)


## Workflow Développement

La branch main sera en read-only le push ne pourra pas se faire dessus directement et empêchant les bypass, elle n'acceptera des merges que de la branche Testing.

Nous aurons la branche Testing qui sera tirée de la branche main, elle sera elle aussi en read-only empêchant ainsi les push, dessus mais a contrario de la Main elle acceptera les bypass afin de permettre des hotfix sans avoir a faire de merge de la develop sur testing.

Ensuite nous, aurons une branch develop qui sera tiré de la testing et qui sera au centre de toutes les opérations. Chaque développeur devra lors de la prise en charge d'une US, d'un bug ou d'une demande, il devra alors tiré une branch de develop avec une bonne convention de nommage qui est par exemple :

- pour l'ajout d'une feature => **feature/CeciEstUneFeature**
en message de commit il devra dans ce cas la l'indiquer comme ceci => **feat : ceci est une feature**

- pour la correction d'un bug => **fix/CeciEstUnFix**
en message de commit il devra dans ce cas la l'indiquer comme ceci => **fix : ceci est un fix**

- pour l'ajout d'une docs => **docs/CeciEstUneDocs**
en message de commit il devra dans ce cas la l'indiquer comme ceci => **docs : ceci est une docs**

**Une règle de pré-commit est mis en place empêchant la création du commit si celui-ci ne contient pas de prefix se trouvant dans cette liste :**

**feat | fix | docs | style | refactor | perf | test | chore**

Le développeur devra par la suite push sa branche est créer une pull request dirigé vers la branche develop, cette PR devra être assigné à un autre développeur qui viendra check les modifications et validé la PR qui sera ensuite merge sur develop.