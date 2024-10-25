
## Table des matières

- [Performance seule](#performance-seule)
- [Tolérance de panne avec performance en lecture](#tolerance-de-panne-lecture)
- [Tolérance de panne avec espace optimisé](#tolerance-de-panne-espace)
- [Haute disponibilité et performance](#haute-disponibilite-performance)

---

### <a name="performance-seule"></a>Performance seule

<details>
  <summary>RAID 0</summary>
  RAID 0 offre la meilleure performance mais n'a pas de tolérance de panne. 
  - **Avantage :** Très rapide, parfait pour des applications exigeantes en vitesse.
  - **Inconvénient :** Perte de données en cas de panne d'un disque.
</details>

### <a name="tolerance-de-panne-lecture"></a>Tolérance de panne avec performance en lecture

<details>
  <summary>RAID 1</summary>
  RAID 1 offre une redondance des données avec une tolérance de panne.
  - **Avantage :** Lecture rapide, sécurité accrue avec redondance.
  - **Inconvénient :** Espace disque réduit de moitié.
</details>

<details>
  <summary>RAID 10</summary>
  RAID 10 combine les avantages de RAID 1 et RAID 0.
  - **Avantage :** Performance élevée en lecture et tolérance de panne.
  - **Inconvénient :** Nécessite un grand nombre de disques, espace disque réduit.
</details>

### <a name="tolerance-de-panne-espace"></a>Tolérance de panne avec espace optimisé

<details>
  <summary>RAID 5</summary>
  RAID 5 optimise l'espace et offre une tolérance de panne.
  - **Avantage :** Bon compromis entre espace disque et sécurité.
  - **Inconvénient :** Performance moindre comparée à RAID 10.
</details>

<details>
  <summary>RAID 6</summary>
  RAID 6 est similaire à RAID 5 mais peut tolérer la panne de deux disques.
  - **Avantage :** Sécurité accrue avec tolérance de panne pour deux disques.
  - **Inconvénient :** Performance en écriture plus lente que RAID 5.
</details>

### <a name="haute-disponibilite-performance"></a>Haute disponibilité et performance

<details>
  <summary>RAID 10</summary>
  Combinaison de RAID 1 et RAID 0 offrant haute disponibilité et grande performance.
</details>

<details>
  <summary>RAID 50</summary>
  Combinaison de RAID 5 et RAID 0 pour une haute disponibilité et une meilleure performance.
</details>

<details>
  <summary>RAID 60</summary>
  Combinaison de RAID 6 et RAID 0 pour haute disponibilité avec une tolérance de panne plus élevée.
</details>