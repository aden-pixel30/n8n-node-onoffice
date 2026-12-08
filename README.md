# n8n-node-onoffice

Nœud n8n privé pour l'API onOffice. Il signe chaque requête (HMAC v2) avec un jeton et un secret rangés dans un **credential chiffré de n8n**. Ces valeurs ne sont jamais visibles dans un workflow ni dans une exécution.

Le dépôt ne contient que ce nœud et son type de credential. Il ne contient aucun jeton, aucun secret, ni aucune donnée onOffice.

## Le problème à résoudre

Pour chaque action, l'API onOffice exige une signature HMAC v2 :

```
hmac = base64( HMAC-SHA256( secret, horodatage + jeton + type_de_ressource + action ) )
```

**Le jeton fait partie du texte à signer.** Avec les seuls nœuds standard de n8n, on se retrouve coincé :
- un nœud Code ou une expression **ne peut pas lire un credential** ;
- le texte à signer doit donc être construit dans les données du workflow, par exemple un nœud Code qui le prépare, puis un nœud Crypto qui le signe ;
- le jeton finit écrit en clair dans un nœud et recopié dans les données de **chaque exécution**, y compris dans les journaux d'erreur.

Résultat : toute personne qui peut ouvrir le workflow ou l'historique des exécutions peut lire le jeton. Et un jeton qui a circulé ainsi doit être considéré comme exposé.

**Les contournements habituels ne règlent pas le problème :**
- mettre le jeton dans une variable d'environnement du serveur : tout workflow de l'instance peut alors la lire ;
- utiliser un coffre de secrets externe dans n8n : c'est une fonction des éditions payantes, absente de l'édition Community.

## Ce que fait ce nœud

- Le jeton et le secret vivent dans un credential **« onOffice API (signé) »**, chiffré par n8n.
- Le nœud **« onOffice : appel signé »** lit ce credential, calcule la signature et envoie la requête lui-même.
- Le jeton ne passe jamais dans les données du workflow : il n'apparaît ni dans un nœud, ni dans une exécution, ni dans un message d'erreur, qui est nettoyé.
- Le credential n'a **pas** de bloc `authenticate`. Un autre nœud, comme HTTP Request, ne peut donc pas s'en servir pour envoyer le jeton vers une autre adresse.
- Le nœud accepte **n'importe quelle action** de l'API (`read`, `get`, `create`, `modify`…), sur n'importe quelle ressource. On lui donne une liste d'actions, comme dans la documentation onOffice.

**Ce qu'il ne change pas :**
- quelqu'un qui peut modifier un workflow utilisant ce credential peut toujours *faire des appels* à onOffice, mais il ne peut plus *lire* le jeton ;
- les droits restent ceux de l'utilisateur API dans onOffice. Pour séparer lecture et écriture, on crée deux utilisateurs API et deux credentials.

## Différence avec le nœud communautaire `n8n-nodes-onoffice`

Comparaison faite le 08/12/2026 avec la version 0.3.3 du paquet npm `n8n-nodes-onoffice`, à partir de son code publié.

| | Nœud communautaire `n8n-nodes-onoffice` | Ce nœud |
|---|---|---|
| **Actions possibles** | une liste fixe d'opérations : 11 ressources (biens, adresses, rendez-vous, tâches…), chacune avec ses opérations | **toute action de l'API**, telle que décrite dans la documentation onOffice |
| **Plusieurs actions en un appel** | une opération par exécution du nœud | liste d'actions, envoyées par paquets de 10 (4 paquets en parallèle) |
| **Pagination** | seulement dans certaines opérations | sur n'importe quelle lecture (`paginate: { pageSize, maxOffset }`) |
| **Jeton et secret** | dans un credential chiffré | dans un credential chiffré |
| **Où se fait la signature** | dans le credential (bloc `authenticate`) | dans le nœud |
| **Réutilisation du credential par un autre nœud** | possible : c'est le rôle du bloc `authenticate`. Un nœud HTTP Request pourrait donc l'utiliser, y compris vers une autre adresse (non testé) | impossible : pas de bloc `authenticate` |
| **Heure de signature** | horloge du serveur n8n | heure lue chez onOffice, recalculée à chaque envoi (marge de ±120 s) |
| **Déclencheur** (événements onOffice) | oui | non |
| **Code** | paquet tiers publié sur npm : chaque mise à jour apporte du code écrit ailleurs sur le serveur | 344 lignes en 3 fichiers, commentaires compris, dans ce dépôt, relisibles et testées |
| **Installation** | depuis l'interface n8n (paquets communautaires) | copie de fichiers sur le serveur (voir [INSTALLATION.md](INSTALLATION.md)) |

**En résumé :** le nœud communautaire est plus confortable pour des opérations courantes, avec des formulaires et un déclencheur. Ce nœud donne accès à toute l'API avec un seul format d'entrée. Son credential ne peut servir qu'à lui, et son code reste entre nos mains.

## Ce que fait le nœud, en détail

| | |
|---|---|
| Entrée | un item par appel ; champ **Actions**, par défaut `{{ $json.actions }}` |
| Format d'une action | `{ actionid, resourcetype, resourceid?, identifier?, parameters?, paginate? }` |
| Sortie | un item par entrée : `{ status, results }`, où `results[i]` est la réponse à la i-ème action |
| Heure | lue dans l'en-tête `Date` d'onOffice, recalculée à chaque envoi |
| Actions simples | envoyées par paquets de 10, 4 paquets en parallèle, résultats remis dans l'ordre |
| Actions `paginate: { pageSize, maxOffset }` | lues page par page (4 en parallèle) jusqu'à une page incomplète ; enregistrements regroupés dans un seul résultat |
| Erreurs onOffice | renvoyées dans `results[i].status`, sans arrêter les autres actions |
| Erreurs du nœud | « Continue On Fail » pris en charge ; jeton et secret remplacés par `***` dans les messages |

Exemple d'actions, préparées par un nœud Code placé avant :

```js
const READ = 'urn:onoffice-de-ns:smart:2.5:smartml:action:read';
return [{ json: { actions: [
  { actionid: READ, resourcetype: 'estate', identifier: 'biens',
    paginate: { pageSize: 500, maxOffset: 5000 },
    parameters: { data: ['Id', 'objektnr_extern'] } },
] } }];
```

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `src/credentials/OnOfficeSigneApi.credentials.ts` | type de credential « onOffice API (signé) » : jeton + secret, champs masqués |
| `src/nodes/OnOfficeAppelSigne/OnOfficeAppelSigne.node.ts` | nœud « onOffice : appel signé » |
| `src/lib/onoffice.ts` | logique d'appel (signature, heure, paquets, pagination), indépendante de n8n |
| `test/onoffice.test.js` | tests de la logique avec un faux serveur onOffice |
| `test/noeud.test.js` | chargement du nœud et du credential comme le fait n8n 2.48, puis exécution simulée |
| `INSTALLATION.md`, `INSTALLATION.en.md` | installation sur un serveur n8n sous Docker |

Les fichiers compilés ne dépendent que de Node.js. `n8n-workflow` ne sert qu'aux types, pendant la compilation.

## Construire et tester

Il faut Node.js 24, comme n8n 2.48.

```bash
npm ci
npm test        # compile dans dist/, puis lance les 13 tests
```

Les tests n'appellent pas onOffice. Ils utilisent des valeurs d'essai (`jeton-essai`, `secret-essai`). La signature est comparée à un calcul de référence fait en Python avec `hmac`.

**Vérifié sur une instance réelle** (n8n 2.48.8, le 08/12/2026), en lecture seule : lecture simple, 23 actions en un appel, pagination de 2 000 enregistrements, `get` sur la liste des champs et sur des photos, mélange d'actions simples et paginées, et erreur onOffice remontée sans planter. Aucun champ `token`, `secret` ou `hmac` dans la sortie. Les actions d'écriture n'ont pas été testées.

## Installer

Le guide pas à pas est dans [INSTALLATION.md](INSTALLATION.md) (en anglais : [INSTALLATION.en.md](INSTALLATION.en.md)).

En résumé :
1. construire `dist/` ;
2. le copier dans `/home/node/.n8n/custom/` à l'intérieur du conteneur. Ce dossier doit être dans un volume ;
3. redémarrer n8n et contrôler le journal ;
4. créer le credential « onOffice API (signé) ».

## Remplacer un appel signé « fait main »

Si les workflows appellent déjà onOffice par un sous-workflow qui signe lui-même les requêtes (nœud Code + nœud Crypto) :
1. Tester sur une **copie** de ce sous-workflow : déclencheur « Execute Workflow Trigger » → « onOffice : appel signé ». Comparer les réponses à celles de l'ancien, sur une lecture simple et sur une lecture paginée.
2. Dans le vrai sous-workflow, remplacer les nœuds de signature et d'appel par ce nœud. Les workflows appelants n'ont rien à changer s'ils envoient déjà `{ actions: [...] }`.
3. Supprimer le nœud qui contenait le jeton, puis **régénérer le jeton** dans onOffice : l'ancien a circulé dans des exécutions passées. Purger ensuite l'historique des exécutions.
