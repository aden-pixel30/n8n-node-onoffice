# n8n-node-onoffice

Nœud n8n privé pour l'API onOffice. Il signe chaque requête (HMAC v2) avec un jeton et un secret rangés dans un **credential chiffré de n8n**. Ces valeurs ne sont jamais visibles dans un workflow ni dans une exécution.

Le dépôt ne contient que ce nœud et son type de credential. Il ne contient aucun jeton, aucun secret, ni aucune donnée onOffice.

## Le problème à résoudre

Chez ADEN, les workflows n8n parlent à onOffice par un seul sous-workflow, la passerelle « Acces Gate OnOffice ». Celle-ci récupère l'heure d'onOffice, signe la requête et l'envoie.

**Pourquoi le jeton est en clair aujourd'hui.** Pour chaque action, onOffice exige une signature HMAC v2 :

```
hmac = base64( HMAC-SHA256( secret, horodatage + jeton + type_de_ressource + action ) )
```

Le jeton fait partie du texte à signer. Avec les nœuds standard de n8n, ce texte doit passer dans les données du workflow : un nœud Code le prépare, puis un nœud Crypto le signe. Or un nœud Code ne peut pas lire un credential. Le jeton est donc écrit en clair dans le nœud Code de la passerelle, puis recopié dans les données de chaque exécution. Le secret, lui, est déjà dans un credential du nœud Crypto.

**Constats de l'audit sécurité (20/11/2026) :**
- une seule clé onOffice, en lecture et en écriture, partagée par 31 workflows ;
- jeton lisible dans le workflow et dans le journal d'une exécution en échec.

**Pistes écartées :**
- jeton dans le fichier `.env` du serveur : refusé le 24/11/2026, car tous les workflows pourraient lire tous les secrets du serveur ;
- coffre de secrets externe dans n8n : fonction réservée à l'édition Enterprise, alors qu'ADEN utilise l'édition Community.

**Ce que ce nœud change :**
- le jeton et le secret vivent dans un credential « onOffice API (signé) », chiffré par n8n ;
- le nœud « onOffice : appel signé » lit le credential, calcule la signature et envoie la requête lui-même ;
- le jeton ne passe plus dans les données du workflow : il n'apparaît ni dans un nœud, ni dans une exécution, ni dans un message d'erreur (le message est nettoyé) ;
- le credential n'a pas de bloc `authenticate`, donc le nœud HTTP Request ne peut pas s'en servir pour envoyer le jeton vers une autre adresse.

**Ce qu'il ne change pas :**
- quelqu'un qui peut modifier un workflow utilisant ce credential peut toujours *faire des appels* à onOffice avec, mais il ne peut plus *lire* le jeton ;
- les droits de l'utilisateur API restent fixés dans onOffice. Prévu à part : un utilisateur en lecture seule et un utilisateur en écriture restreinte, chacun avec son credential.

## Ce que fait le nœud

Il reprend le comportement de la passerelle actuelle, pour que les workflows qui l'appellent n'aient rien à changer.

| | |
|---|---|
| Entrée | un item par appel ; champ **Actions**, par défaut `{{ $json.actions }}` |
| Format d'une action | `{ actionid, resourcetype, resourceid?, identifier?, parameters?, paginate? }` |
| Sortie | un item par entrée : `{ status, results }`, où `results[i]` est la réponse à la i-ème action |
| Heure | lue dans l'en-tête `Date` d'onOffice (la signature n'est valable que ±120 s), recalculée à chaque envoi |
| Actions simples | envoyées par paquets de 10, 4 paquets en parallèle, résultats remis dans l'ordre |
| Actions `paginate: { pageSize, maxOffset }` | lues page par page (4 en parallèle) jusqu'à une page incomplète ; enregistrements regroupés dans un seul résultat |
| Erreurs | « Continue On Fail » pris en charge ; jeton et secret remplacés par `***` dans les messages |

Exemple d'actions, préparées par un nœud Code dans le workflow appelant :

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

Les fichiers compilés ne dépendent que de Node.js. `n8n-workflow` sert seulement aux types, pendant la compilation.

## Construire et tester

Il faut Node.js 24, comme n8n 2.48.

```bash
npm ci
npm test        # compile dans dist/, puis lance les 13 tests
```

Les tests n'appellent pas onOffice. Ils utilisent des valeurs d'essai (`jeton-essai`, `secret-essai`). La signature est comparée à un calcul de référence fait en Python avec `hmac`.

## Installer sur le serveur n8n (Docker)

Le guide pas à pas, tiré de l'installation faite le 08/12/2026, est dans [INSTALLATION.md](INSTALLATION.md) (en anglais : [INSTALLATION.en.md](INSTALLATION.en.md)).

En résumé : construire `dist/`, le copier dans `/home/node/.n8n/custom/` à l'intérieur du conteneur (ce dossier doit être dans un volume), redémarrer n8n, contrôler le journal, puis créer le credential « onOffice API (signé) ».

## Mise en service dans la passerelle

1. Tester sur une **copie** de la passerelle : déclencheur « Appel depuis un workflow » → « onOffice : appel signé ». Comparer les réponses à celles de la passerelle actuelle, sur une lecture simple et sur une lecture paginée.
2. Dans la vraie passerelle, remplacer les nœuds « TIME », « Jeton onOffice + textes à signer », « HMAC » et « Appeler onOffice » par ce nœud. Mettre à jour la note adhésive.
3. Supprimer le jeton du nœud Code retiré, puis faire tourner le jeton dans onOffice : l'ancien a circulé dans des exécutions passées. Purger ensuite l'historique des exécutions.
