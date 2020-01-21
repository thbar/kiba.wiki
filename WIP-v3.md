Kiba ETL est un outil léger pour la conception de pipelines de traitement de données avec Ruby.

Le DSL proposé par Kiba encourage la création de composants (sources/transformées/destinations) réutilisables et testables, ce qui permet de réduire le coût total de conception et de maintenance.

Ruby dispose de nombreuses librairies pré-existantes. Cette versatilité est particulièrement utile dans le domaine de l'ETL, qui implique de se connecter à des systèmes variés, et de travailler dans des formats nombreux.

Kiba ETL se compose de 3 parties:
- Kiba (OSS) - the core part
- Kiba Common (OSS) - commonly used components 
- Kiba Pro (Commercial)

Le développement de Kiba ETL est fundé par LoGeek SARL, une société française de consulting, qui édite également Kiba Pro.

### Concepts

Dans Kiba ETL, un job ETL déclare des sources, transformations et destinations comme suit:

:annonce: voir plus bas pour la recommandation concrète sur l'organisation du code

```ruby
job = Kiba.parse do
  source SomeSource, parameters...
  transform SomeTransform, parameters...
  transform SomeOtherTransform, parameters...
  transform do |row|
    # modify the row here
  end
  destination SomeDestination, parameters...
end
```

Les sources, transformations et destinations sont de simples objets Ruby (PORO) qui doivent vérifier un nombre limité de propriétés (voir plus bas).

Une fois que le job est "parsé", on peut l'exécuter avec la commande suivante:

```ruby
Kiba.run(job)
```

Cette API vous permet de créer des lignes de commande (ex: Rake, Thor), pour des commandes lancées par un cron ou manuellement, mais aussi de travailler au coeur de votre application, de façon plus réactive (ex: dans un job Sidekiq, qui serait créé consécutivement à un évènement externe par exemple un appel API).

:attention: nous recommandons de n'exécuter un job parsé qu'une fois (pour éviter de conserver de l'état.

:attention: see legacy notes (la commande "kiba" est supprimée)

Lorsque vous lancez `Kiba.run`, la ou les sources vont émettre des rows, qui vont être transmises successivement à chaque transform, puis à la ou les destinations (voir fonctionnement détaillé du runner plus bas).

#### Comment créer une source ?

Une source est simplement une classe Ruby chargée de lire des lignes, et de les émettre dans le pipeline.

Une source Kiba ETL est une classe qui implémente:
- un constructeur
- la méthode `each`

#### Comment créer une transform ?

:annonce: lien legacy pour transforms v1 et absence de streaming runner

Deux modalités existent:
- block transform (retourne nil ou la row)
- classe (retourne 0 ou 1 row, mais peut "yielder" un nombre arbitraire de rows)

#### Comment créer une destination ?

#### Pré et post processeurs

:annonce: attention un post processeur ne sera exécuté que si la totalité du pipeline a tourné.

#### Gestion des ressources

#### Recommmandation sur la structuration des jobs

:annonce: précédemment on travaillait avec des fichiers .etl (c'était le choix recommandé en v1)

The current guideline to implement Kiba jobs is to use a module like this:

```ruby
module MyApp
  module ETL
    module TheJob
      module_function
      
      def setup(config...)
        Kiba.parse do
          source ...
          transform ...
          transform ...
          destination ...
        end
      end
    end
  end
end
```

#### Extending the Kiba DSL

Pour améliorer la réutilisation et le niveau d'abstraction, on peut vouloir souhaiter disposer d'autres mots-clés que `source`, `transform` et `destination`.

Cela est parfaitement possible. Nous recommandons d'utiliser des modules dédiés comme suit:

TODO: "injecter How to extend the Kiba DSL?", avec peut-être une note sur la testabilité, séparer la partie DSL de la partie code elle-même.

