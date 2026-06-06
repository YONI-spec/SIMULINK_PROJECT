# Plan Portfolio Ingénieur - Session 06/06/2026

## Profil cible
**Ingénieur simulation & modélisation physique** (physique + Simulink)

Secteurs visés : spatial (CNES, ESA, ArianeGroup), défense/drones (Safran, MBDA), énergie, R&D industrielle.

---

## Projets existants (à valoriser)

| Fichier | Système | État |
|---------|---------|------|
| `InvertedPendulum.slx` | Pendule inversé (équation non linéaire, u=constante) | Ébauche |
| `InvertedPendulum1.slx` | Variante pendule inversé | Ébauche |
| `PendulumController.slx` | Contrôleur pendule | Ébauche |
| `CartBase.slx` | Chariot (cart-pendulum) | Ébauche |
| `Quadrotor.slx` | Drone quadrotor | Ébauche |
| `satellite_1_axe.slx` | Satellite 1 axe | Ébauche |
| `fusee.slx` | Fusée | Ébauche |
| `rlc_simscape.slx` | Circuit RLC (Simscape) | Ébauche |
| `guided_rlc_exploratory.slx` | RLC exploratoire | Ébauche |
| `pendulum.slx` | Pendule simple | Ébauche |
| `dc_motor.slxc` | Moteur DC | Cache seulement |
| `Project_1.slx` / `ProjectModel.slx` | Projets généraux | Ébauche |

---

## 3 Projets Flagship à finir (priorité)

### 1. Pendule Inversé + Contrôleur LQR/PID
- **Base** : `InvertedPendulum.slx` + `PendulumController.slx`
- **Équation actuelle** : `θ̈ = -(g/l)·sin(θ) - (cos(θ)/l)·u` avec u=1 (pas encore de contrôle réel)
- **À faire** :
  - [ ] Remplacer Constant1 par un vrai retour d'état (LQR ou PID)
  - [ ] Linéariser autour de θ=π (position haute)
  - [ ] Simuler : stabilisation depuis θ₀ = 0.9π
  - [ ] Tracer : θ(t), θ̇(t), u(t), erreur
- **Pourquoi ça impressionne** : passage équations physiques → contrôle automatique

### 2. Quadrotor - Stabilisation
- **Base** : `Quadrotor.slx`
- **À faire** :
  - [ ] Vérifier/compléter le modèle 6-DDL (ou au moins stabilisation sur 1 axe)
  - [ ] Ajouter PID sur altitude et angles (roll, pitch)
  - [ ] Simuler : décollage, maintien altitude, perturbation
  - [ ] Tracer : z(t), φ(t), θ(t), ψ(t), commandes moteurs
- **Pourquoi ça impressionne** : aérospatiale + contrôle + physique newtonienne

### 3. Satellite 1 Axe - Contrôle d'attitude
- **Base** : `satellite_1_axe.slx`
- **À faire** :
  - [ ] Compléter avec contrôleur d'attitude (PD ou roue à réaction)
  - [ ] Simuler : pointage vers cible, rejet perturbation
  - [ ] Tracer : angle(t), couple(t), erreur de pointage
- **Pourquoi ça impressionne** : niche spatiale, rare dans les portfolios étudiants

---

## Pipeline pour chaque projet

```
Équations physiques → Modèle Simulink → Simulation → Analyse résultats → Rapport PDF
```

---

## Ce qu'on apprendra ensemble (prochaines sessions)

- [ ] Documenter chaque modèle (README par projet)
- [ ] Générer des rapports PDF techniques (équations + résultats)
- [ ] Structurer le GitHub proprement
- [ ] Ajouter des GIFs/images des scopes Simulink
- [ ] Rédiger une page de présentation du portfolio

---

## Notes techniques - InvertedPendulum.slx (analysé le 06/06/2026)

Structure interne :
- 2 intégrateurs en cascade : `ddtheta → dtheta → theta`
- CI : `theta₀ = 0.9π` (18° du sommet, position instable)
- `sin(theta) × (-g/l)` + `cos(theta) × (-1/l) × u` → `ddtheta`
- Entrée u = Constant (valeur 1) — pas encore de vrai contrôleur
- Scope sur theta uniquement

---

## Ordre de travail suggéré

1. **Maintenant** : cours de physique statique (priorité académique)
2. **Ensuite** : reprendre les projets Simulink dans l'ordre ci-dessus
3. **En parallèle** : apprendre à documenter / rédiger les rapports
