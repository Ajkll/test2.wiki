# Table des matières

- [Performance seule](#performance-seule)
- [Tolérance de panne avec performance en lecture](#tolerance-de-panne-lecture)
- [Tolérance de panne avec espace optimisé](#tolerance-de-panne-espace)
- [Haute disponibilité et performance](#haute-disponibilite-performance)

---

### Performance seule <a name="performance-seule"></a>

**RAID 0** offre la meilleure performance, mais sans tolérance de panne.
- **Avantage :** Très rapide, parfait pour les applications exigeantes en vitesse.
- **Inconvénient :** Risque de perte de données en cas de panne d'un disque.

---

### Tolérance de panne avec performance en lecture <a name="tolerance-de-panne-lecture"></a>

**RAID 1** fournit une redondance des données avec une tolérance de panne.
- **Avantage :** Lecture rapide et sécurité accrue grâce à la redondance.
- **Inconvénient :** Espace disque réduit de moitié.

**RAID 10** combine les avantages des RAID 1 et RAID 0.
- **Avantage :** Haute performance en lecture et tolérance de panne.
- **Inconvénient :** Nécessite de nombreux disques, réduisant l'espace disponible.

---

### Tolérance de panne avec espace optimisé <a name="tolerance-de-panne-espace"></a>

**RAID 5** optimise l'espace et offre une tolérance de panne.
- **Avantage :** Bon compromis entre espace disque et sécurité.
- **Inconvénient :** Moins performant que RAID 10.

**RAID 6** est similaire à RAID 5 mais supporte la panne de deux disques.
- **Avantage :** Sécurité accrue avec tolérance de panne pour deux disques.
- **Inconvénient :** Écriture plus lente comparée à RAID 5.

---

### Haute disponibilité et performance <a name="haute-disponibilite-performance"></a>

- **RAID 1 + RAID 0** : Haute disponibilité et grande performance.
- **RAID 5 + RAID 0** : Haute disponibilité avec performance améliorée.
- **RAID 6 + RAID 0** : Haute disponibilité et tolérance de panne plus élevée.
