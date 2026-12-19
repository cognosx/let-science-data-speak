# Banque de questions : 50 questions à poser aux données de la science

*Faire parler les données de la science* · licence CC BY 4.0 · version 1, décembre 2026

Cette banque accompagne la vidéo « 50 questions à poser aux données de la science » et la série *Let Science Data Speak* (Livre 1, ch. 16 ; Livre 3, ch. 3). Elle est libre : enseignants, bibliothécaires, encadrants et écoles doctorales peuvent la copier, la traduire et l'adapter, en citant la source.

Chaque question existe en deux versions :

- une **question simple**, qui décrit (combien, qui, où) ;
- une **question qui compte**, sur le même sujet, plus haut sur l'échelle de valeur, avec un lecteur qui peut agir.

Chaque ligne donne aussi les **données** qui y répondent et la **limite** à écrire à côté du résultat.

---

## 1. L'échelle de valeur

Une question peut monter de cinq échelons. Plus elle monte, plus elle est utile, et plus elle demande de prudence.

| Échelon | Ce que la question fait | Exemple (paludisme au Cameroun) | Ce qu'il faut ajouter |
| --- | --- | --- | --- |
| 1. Décrire | Compter, situer | Combien d'articles sur le paludisme au Cameroun depuis 2010 ? | La base, la date de recherche, la requête |
| 2. Comparer | Mettre face à un besoin ou à une référence | … par rapport au fardeau de la maladie, et aux pays voisins ? | Une référence juste (fardeau, population, autre pays) |
| 3. Relier | Croiser deux sources | … et combien mènent à un essai clinique ou à un brevet ? | Le taux de correspondance entre les sources |
| 4. Expliquer, avec prudence | Chercher une cause | Le programme de financement a-t-il changé qui dirige ces études ? | Un groupe de comparaison ; jamais les comptages seuls |
| 5. Décider | Éclairer un choix, pour un lecteur nommé | Que devrait financer le programme national en 2028 ? | Le lecteur, les options, ce que les données ne disent pas |

**Quatre règles**

1. **Nommez le lecteur.** Une question qui compte a quelqu'un qui peut agir : un financeur, un ministère, une équipe, une revue.
2. **Gardez la limite.** Chaque résultat va avec une phrase « ce que ça ne dit pas ».
3. **Vérifiez la couverture.** Un trou dans votre corpus peut être un trou dans la base, surtout pour l'Afrique, les autres langues et la littérature grise.
4. **Pas de cause avec des comptages seuls.** L'échelon 4 demande une comparaison juste (Livre 3, effets des financements).

---

## 2. Les 50 questions, source par source

### Articles et preprints (5)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 1 | Combien d'articles par an sur mon sujet ? | Mon domaine grandit-il plus vite que la science en général ? | 2 | OpenAlex, PubMed, Europe PMC | La croissance peut venir de la base, pas du domaine |
| 2 | Quels pays publient le plus ? | Les pays qui portent le fardeau publient-ils à la hauteur de ce fardeau ? | 2 | OpenAlex + fardeau (GBD/IHME) | Publier n'est pas soigner ; la base couvre mal certains pays |
| 3 | Quelles revues publient mon sujet ? | Les résultats paraissent-ils là où les décideurs et praticiens les lisent ? | 2 | OpenAlex (sources, accès ouvert) | Être lu ne se mesure pas avec le lieu de publication |
| 4 | Combien de preprints sur mon sujet ? | Combien de preprints ne sont jamais publiés, et sur quels sujets ? | 3 | medRxiv, bioRxiv, liens preprint-article dans OpenAlex/Crossref | Les liens manquent souvent ; non publié ne veut pas dire faux |
| 5 | Quelle part est en accès ouvert ? | Les chercheurs du pays étudié peuvent-ils lire les études faites chez eux ? | 2 | OpenAlex (statut d'accès ouvert) | Accès ouvert ne veut pas dire lu ni compris |

### Thèses et littérature grise (3)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 6 | Combien de thèses sur mon sujet ? | Que ratent les revues de la littérature qui ignorent les thèses africaines ? | 3 | Portails de thèses nationaux, HAL, DART-Europe, OATD | Beaucoup de thèses ne sont pas en ligne |
| 7 | Quels rapports existent sur mon sujet ? | Les rapports des ministères et de l'OMS disent-ils autre chose que les articles ? | 3 | WHO IRIS, sites des ministères, banques de rapports | Les rapports ne sont pas évalués par les pairs |
| 8 | Combien de travaux en français ou en portugais ? | Quelles connaissances se perdent quand on cherche seulement en anglais ? | 2 | OpenAlex (langue), bases régionales | La langue est mal codée dans les bases |

### Citations (4)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 9 | Quels articles sont les plus cités ? | Qui est cité, et quelles voix restent invisibles ? | 2 | OpenAlex, OpenCitations | Cité ne veut pas dire juste, ni utile |
| 10 | Mon domaine est-il très cité ? | Comparé à des articles du même domaine et de la même année, où se situe-t-il ? | 2 | OpenAlex (percentiles, citations normalisées) | Une moyenne cache des écarts énormes |
| 11 | Qui cite les travaux africains ? | Les études africaines sont-elles citées par les études qui décident des traitements ? | 3 | OpenAlex (citations), revues systématiques, recommandations | Une citation peut être une critique |
| 12 | Combien d'autocitations ? | Le classement change-t-il sans les autocitations ? | 2 | OpenAlex (auteurs, références) | L'autocitation est souvent normale |

### Brevets (4)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 13 | Combien de brevets sur mon sujet ? | Combien d'inventions réelles, une fois les familles regroupées ? | 1 | Lens.org, PATENTSCOPE, Espacenet | Un brevet n'est pas un produit |
| 14 | Qui dépose les brevets ? | Qui contrôlera l'accès aux futurs produits, et pour quels pays ? | 3 | Lens.org (déposants, pays de protection) | Les licences et accords ne sont pas visibles |
| 15 | Les brevets citent-ils des articles ? | Quelle part de l'innovation vient de la recherche publique, et de quels pays ? | 3 | Lens.org (citations de brevets vers articles) | Toutes les sources d'une invention ne sont pas citées |
| 16 | Les brevets augmentent-ils ? | Où l'innovation avance-t-elle sans que la recherche publique suive, ou l'inverse ? | 3 | Lens.org + OpenAlex | Délai de 18 mois avant publication des brevets |

### Entreprises (3)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 17 | Quelles entreprises travaillent sur mon sujet ? | Quels produits arrivent aux patients, et lesquels s'arrêtent en route ? | 3 | Pipelines publiés, ClinicalTrials.gov (promoteurs), Lens.org | Les arrêts sont rarement expliqués |
| 18 | Les entreprises publient-elles ? | La recherche industrielle est-elle visible pour la science publique ? | 2 | OpenAlex (affiliations entreprises) | Beaucoup reste secret ou dans des brevets |
| 19 | Qui collabore avec l'industrie ? | Où mon équipe peut-elle apporter ce que l'industrie n'a pas ? | 5 | OpenAlex + Lens.org | Une collaboration publiée n'est qu'une partie des liens |

### Financements (5)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 20 | Qui finance mon sujet ? | Le financement suit-il le fardeau de la maladie ? | 2 | Remerciements de financement (OpenAlex, Crossref), NIH RePORTER, G-FINDER, UKRI GtR | Les remerciements sont incomplets |
| 21 | Combien d'argent sur mon sujet ? | Quelles maladies reçoivent moins que leur fardeau ? | 2 | G-FINDER, bases des financeurs + GBD | Les montants ne sont pas toujours publics |
| 22 | Quels financeurs sont africains ? | Qui finance les études dirigées depuis l'Afrique, et qui finance les autres ? | 3 | Financements + positions d'auteurs | Un financeur national peut passer par un partenaire étranger |
| 23 | Le financement a-t-il augmenté les publications ? | Comparés à des chercheurs semblables non financés, les financés ont-ils fait plus ou mieux ? | 4 | Bases de financeurs + OpenAlex + groupe témoin | Sans groupe témoin, aucune conclusion causale |
| 24 | Que finance un programme ? | Que devrait financer ce programme l'an prochain, et pourquoi ? | 5 | Tout ce qui précède | Les données éclairent ; la décision reste politique |

### Essais cliniques (5)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 25 | Combien d'essais enregistrés ? | Combien d'essais terminés n'ont jamais publié de résultats ? | 3 | ClinicalTrials.gov, WHO ICTRP, PACTR + PubMed | Les résultats peuvent être ailleurs (rapports, registres) |
| 26 | Où ont lieu les essais ? | Les essais ont-ils lieu là où vivent les malades ? | 2 | Registres (sites) + fardeau | Un site enregistré n'est pas toujours actif |
| 27 | Qui dirige les essais ? | Les essais faits en Afrique sont-ils dirigés depuis l'Afrique ? | 2 | Registres (investigateur principal, promoteur) | Le champ « investigateur » est souvent vide |
| 28 | Combien de participants ? | Les femmes, les enfants et les personnes âgées sont-ils représentés comme dans la maladie ? | 2 | Registres (critères, résultats) | Données de participants souvent absentes |
| 29 | Combien d'essais arrêtés ? | Pourquoi les essais s'arrêtent-ils, et quelles questions restent sans réponse ? | 3 | Registres (statut, raison d'arrêt) | La raison d'arrêt est souvent vague |

### Données et logiciels (3)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 30 | Les données sont-elles partagées ? | Peut-on refaire les études clés de mon domaine ? | 3 | DataCite, Zenodo, déclarations de disponibilité des données | « Disponible sur demande » n'est pas disponible |
| 31 | Quels logiciels sont utilisés ? | Mon domaine dépend-il d'outils non maintenus ou payants ? | 2 | Mentions de logiciels, Software Heritage, GitHub | Les logiciels sont rarement cités |
| 32 | Quels jeux de données sont réutilisés ? | Quels jeux de données africains nourrissent la science mondiale, avec ou sans leurs auteurs ? | 3 | DataCite (citations de données) + OpenAlex | Les citations de données sont encore rares |

### Documents politiques (4)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 33 | Ma recherche est-elle citée dans les politiques ? | Sur quelles preuves reposent les recommandations, et que manque-t-il ? | 3 | Overton (payant), WHO IRIS, recommandations de l'OMS | Beaucoup de politiques ne citent rien |
| 34 | Quelles études cite l'OMS ? | Les études africaines comptent-elles dans les recommandations qui concernent l'Afrique ? | 3 | Recommandations + références + affiliations | Une recommandation cite des revues, pas toujours les études |
| 35 | Combien de temps entre l'étude et la politique ? | Où les preuves attendent-elles trop longtemps avant d'être utilisées ? | 3 | Dates des articles + dates des documents | Le délai dépend aussi des procédures |
| 36 | Les politiques citent-elles des preprints ? | Les preprints cités ont-ils changé après évaluation, et la politique a-t-elle suivi ? | 3 | Documents politiques + liens preprint-article | Peu de cas ; à traiter un par un |

### Attention en ligne (2)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 37 | Mon article est-il partagé ? | L'attention en ligne suit-elle la qualité, ou le buzz ? | 2 | Altmetric (payant), mentions dans la presse | L'attention n'est pas l'impact |
| 38 | Quels sujets font parler les médias ? | Quels sujets importants pour la santé restent invisibles dans les médias ? | 2 | Mentions de presse + fardeau | Les médias locaux sont mal couverts |

### Évaluation et rétractions (3)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 39 | Combien d'articles rétractés ? | Combien d'articles rétractés sont encore cités, et par qui ? | 3 | Retraction Watch (via Crossref), OpenAlex | Une rétractation n'explique pas toujours l'erreur |
| 40 | Y a-t-il des signaux d'alerte ? | Combien de conclusions de mon domaine reposent sur des articles douteux ? | 3 | Retraction Watch, PubPeer, revues systématiques | Un signal n'est pas une preuve de fraude |
| 41 | Combien de temps dure l'évaluation ? | Les délais de publication retardent-ils des résultats urgents ? | 2 | Dates de soumission et d'acceptation | Ces dates sont absentes de beaucoup de revues |

### Chercheurs et institutions (3)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 42 | Où travaillent les auteurs ? | Quelles institutions africaines dirigent, et lesquelles fournissent seulement les données ? | 2 | OpenAlex (institutions, ROR, positions d'auteurs) | Les affiliations sont mal liées pour certaines institutions |
| 43 | Combien de chercheurs partent à l'étranger ? | Combien reviennent, ou collaborent depuis l'étranger avec leur pays ? | 3 | OpenAlex (historique d'affiliations), ORCID | Parler de groupes, jamais de personnes nommées |
| 44 | Combien de femmes parmi les auteurs ? | Les femmes dirigent-elles autant d'études qu'elles en signent ? | 2 | Positions d'auteurs + méthode de genre validée | L'inférence du genre par le prénom fait des erreurs ; la publier |

### Combiner deux sources (6)

| # | Question simple | Question qui compte | Échelon | Données | Limite |
| --- | --- | --- | --- | --- | --- |
| 45 | Combien d'articles et combien d'essais ? | Combien d'articles prometteurs mènent à un essai, et en combien de temps ? | 3 | OpenAlex + registres (numéros d'essais dans les articles) | Donner le taux de correspondance |
| 46 | Combien d'articles et combien de brevets ? | Quels pays font la recherche, et lesquels possèdent l'invention ? | 3 | OpenAlex + Lens.org | Les citations brevet-article sont incomplètes |
| 47 | Qui finance, qui publie ? | L'argent arrive-t-il aux équipes qui dirigent les études dans le pays ? | 3 | Financements + positions d'auteurs | Les remerciements ne disent pas les montants |
| 48 | Combien d'articles et combien de politiques ? | Quelles preuves locales manquent aux politiques locales ? | 3 | OpenAlex + documents politiques | Les politiques citent peu |
| 49 | Combien d'essais et combien de produits ? | Quels essais réussis ne sont jamais devenus des produits accessibles ? | 3 | Registres + pipelines + autorisations de mise sur le marché | Les données de produits sont dispersées |
| 50 | Mon domaine en chiffres ? | Où mon domaine est-il fort, où est-il absent, et que faire en premier ? | 5 | Toutes les sources ci-dessus | Une carte des preuves ne remplace pas le terrain |

---

## 3. Faire monter une question : un exemple complet

Sujet : le vaccin antipaludique en Afrique (le cas du Livre 2).

1. **Décrire.** Combien d'articles sur le vaccin antipaludique depuis 2015 ?
2. **Comparer.** Quelle part de ces articles a un auteur principal dans un pays africain, comparé à la part du fardeau de l'Afrique ?
3. **Relier.** Parmi les essais de vaccins enregistrés en Afrique, combien sont dirigés depuis l'Afrique, et combien ont publié leurs résultats ?
4. **Expliquer, avec prudence.** Les équipes africaines qui ont reçu un financement direct dirigent-elles plus d'essais que des équipes semblables sans ce financement ?
5. **Décider.** Pour un financeur régional : quels centres soutenir pour que les prochains essais soient dirigés et publiés depuis l'Afrique ?

À chaque échelon, écrivez ce que la réponse ne dit pas. Par exemple, à l'échelon 2 : *la position d'auteur montre le crédit, pas qui a fait le travail.*

---

## 4. Les 8 tests d'une bonne lacune (Livre 3, ch. 3)

Une case vide dans votre carte est une lacune **possible**. Avant de l'écrire dans une thèse ou une demande de financement, posez ces huit questions :

1. **Ma recherche était-elle assez bonne ?** Synonymes, autres langues, bases régionales.
2. **Le travail est-il enregistré mais pas encore publié ?** Registres d'essais, bases de financements.
3. **Est-il en preprint ?** medRxiv, bioRxiv et autres serveurs.
4. **Est-il dans des thèses ou des rapports ?** Portails de thèses, OMS, sites des gouvernements.
5. **Existe-t-il sous un autre nom ?** Recherche sémantique à partir de quelques articles proches.
6. **Est-il dans une revue récente ?** Lire les parties « recherches futures » des dernières revues.
7. **Les experts sont-ils d'accord ?** Demander à deux personnes qui connaissent le domaine.
8. **Cela compte-t-il ?** Combler cette lacune changerait-il une pratique, une politique ou une compréhension pour quelqu'un qui en a besoin ?

Une lacune qui passe les huit tests est réelle. Notez comment vous l'avez testée : les relecteurs font plus confiance à une lacune quand on montre la preuve qu'elle existe.

---

## 5. Fiche à remplir pour votre question

| Champ | Votre réponse |
| --- | --- |
| Ma question simple | |
| Ma question qui compte | |
| Échelon visé (1 à 5) | |
| Le lecteur qui peut agir | |
| Les données qui répondent (sources, date de recherche) | |
| La deuxième source, si je relie | |
| Le groupe de comparaison, si j'explique | |
| Ce que la réponse ne dira pas | |
| Le livrable (graphique, note politique, tableau de bord, article) | |

Envoyez votre question dans les commentaires avant une « Clinique des questions » : nous la faisons monter d'un cran en direct.

---

## Citer cette banque

Mbogning Fonkou, M. D. (2026). *Banque de questions : 50 questions à poser aux données de la science* (version 1). Série *Let Science Data Speak*. Licence CC BY 4.0.

Les sources de données citées changent : vérifiez leur accès et leur couverture avant chaque usage. Les sources marquées « payant » ont souvent un accès gratuit limité pour la recherche.
