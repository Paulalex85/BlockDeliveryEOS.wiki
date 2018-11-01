### Scénario de livraison

1. La commande est initialisée par un des acteurs. Il contient le prix de la commande, le prix de la livraison, le délai pour livrer, la description texte de la commande. 

2. Chaque acteur valide les termes de la commande ou peut l'annuler si cela ne lui convient pas. Le vendeur et l'acheteur envoient par la même occasion un hash qui sera utilisé plus tard. L'acheteur paye à ce moment et le montant est bloqué dans le contrat. La commande est maintenant validée. Le vendeur valide l'étape quand la commande est prête.

4. Le livreur récupère la commande, pour valider cette étape, il doit entrer la clé correspondant au hash entré précédemment par le vendeur.

5. Le livreur livre à l'acheteur, il doit entrer la clé correspondant au hash entré précédemment par l'acheteur. Sans cette étape, la commande reste bloquée et le montant de la vente ne peut être délivré au vendeur et livreur.

### Annulation

2 possibilités d'annuler la commande en cours : 
- Avant que tout les acteurs valide la commande, n'importe qui peut annuler la commande pour signifier que cela ne correspond pas à leurs attentes.
- L'acheteur peut annuler après la validation. Cependant la totalité du montant peut ne pas être remboursée. 

### Recherche de livreur

Dans le cas où on souhaite trouver un livreur aléatoirement, il est possible de mettre une offre pour réaliser la commande. On décrit le montant de la livraison et les livreurs présent sur la zone géographique pourront répondre à l'offre. Lorsque l'acheteur le décide, il prend le meilleur livreur. Le meilleur livreur est déterminé par celui qui a bloqué le plus de token dans la zone géographique et qui a répondu à l'offre. Le fait d'avoir mis une offre n'oblige pas l'acheteur à sélectionner le meilleur livreur, il peut parfaitement annuler son offre ou en créer une autre en sélectionnant le livreur de son choix.

### Capacité de livraison 

Pour pouvoir livrer, un livreur est obligé de bloquer un minimum de token dans la zone géographique. Le nombre de commandes qu'il peut réaliser simultanément est déterminé par cette capacité. La capacité de livraison est déterminée par le rapport entre le nombre de token bloqué par le livreur et la totalité des tokens bloqué par les livreurs de la zone. A cela s'ajoute le nombre de commandes de l'heure ou de la journée pour établir la capacité. Un livreur qui bloque ses tokens mais ne réalise aucune action sera pénalisé en faisant automatiquement débloquer ses tokens et en appliquant un délai avant de pouvoir bloquer des tokens et ainsi pouvoir livrer.

### Location de tokens

Au lieu de bloquer ses tokens dans de zones géographiques dans l'optique de revendre des courses obtenues, il est possible de louer ses tokens à un taux d’intérêt. Leur mise à disposition n'est pas limitée par une zone géographique. Le taux d’intérêt est libre, la mise à disposition est limité dans le temps et il n'est pas possible d'annuler la mise à disposition uniquement si les 2 parties le souhaitent. Un livreur peut louer des tokens de loueurs différents.

Le gain pour le loueur est calculé comme ceci : 
(taux d'intérêt * nombre de tokens loué / nombre de tokens total) * prix de la livraison.

L'intérêt de cette location de tokens est que les nouveaux livreurs ou les livreurs occasionnels pourront livrer. En effet, l'achat de tokens ou être dans les listes de préférences n'est pas évident pour un nouveau livreur. Cela va ainsi permettre à ces utilisateurs de participer à l'économie avant d'éventuellement réaliser un investissement de tokens ou d'augmenter ses relations avec les autres acteurs. 

### Liste de préférence et blackliste

Chaque acteur pourra avoir une liste de préférence et une blackliste. Cela est plus pertinent pour les clients et les vendeurs. Ainsi, lors de la recherche automatique d'un livreur, le classement de la liste de préférence est prioritaire par rapport aux utilisateurs avec le plus de tokens. Ainsi, cela permettra de sélectionner les livreurs de son choix. Un vendeur pourra forcer l'utilisation de sa liste de livreurs ou laisser le choix au client. 

Une blackliste est aussi possible. Elle permet de bloquer les utilisateurs non-désirables. En effet, si le livreur est présent dans la blackliste du vendeur ou du client, il ne pourra pas réaliser la livraison. Les raisons de l'ajout du livreur dans la blackliste sont propres aux acteurs. 
