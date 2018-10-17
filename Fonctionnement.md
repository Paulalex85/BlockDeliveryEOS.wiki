### Scénario de livraison

1. La commande est initialisé par un des acteurs. Il contient le prix de la commande, le prix de la livraison, le délai pour livrer, la description texte de la commande. 

2. Chaque acteur valide les termes de la commande ou peut l'annuler si cela ne lui convient pas. Le vendeur et l'acheteur envoient par la même occasion un hash qui sera utilisé plus tard.

3. La commande est maintenant validé. Le vendeur valide l'étape quand la commande est prête.

4. Le livreur récupère la commande, pour valider cette étape il doit entrer la clé correspondant au hash entré précédemment par le vendeur.

5. Le livreur livre à l'acheteur, il doit entrer la clé correspondant au hash entré précédemment par l'acheteur. Sans cette étape, la commande reste bloqué et le montant de la vente ne peut être délivré au vendeur et livreur.