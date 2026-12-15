# Verdichter-Leistungsregelung

## Übersicht

Die Leistungsregelung der Verdichter erfolgt über einen PID-Regler auf Basis der Austrittstemperatur.

Zur Verbesserung des dynamischen Verhaltens beim Start sowie bei Lastwechseln wird der Sollwert des PID-Reglers adaptiv aus dem Sollwert und dem aktuellen Istwert gebildet.

Dadurch werden:

* harte Regelsprünge reduziert,
* Überschwinger minimiert,
* Verdichterstarts weicher ausgeführt,
* stabile Übergänge bei Stufenwechseln erreicht.

---

## Adaptive Sollwertbildung

### Warmwasserbetrieb

Im Warmwasserbetrieb wird der PID-Sollwert wie folgt berechnet:

$$
Sw_{pid}(t)=min\left(
\frac{Sw(t)+Ist(t)}{2},
Sw(t)
\right)
$$

Dadurch nähert sich der PID-Sollwert beim Start kontrolliert dem eigentlichen Sollwert an.

### Kaltwasserbetrieb

Im Kaltwasserbetrieb erfolgt die Sollwertbildung analog:

$$
Sw_{pid}(t)=max\left(
\frac{Sw(t)+Ist(t)}{2},
Sw(t)
\right)
$$

---

#### Vorteile

* sanfter Leistungsaufbau,
* reduzierte Überschwinger,
* geringere Verdichterbelastung,
* stabilerer Regelkreis.

---

### Sollwertverlauf im Warmwasserbetrieb

#### PT1-Systemverhalten (τ = 3 min)
🔵 Setpoint
🟢 Value
🟠 Pid Setpoint
```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1F77B4, #FF7F0E, #00FF00, #FF0000"
---
xychart-beta
  title "Warmwasser-Regelverhalten"

  x-axis "Zeit [min]" [0,1,2,3,4,5,6,7,8,9,10,11,12,13]
  y-axis "Temperatur [°C]" 40 --> 70

  line "Sollwert Sw(t)"     [65,65,65,65,65,65,65,65,65,65,65,65,65,65]
  line "PID-Sollwert"       [53.5,56.2,58.4,60.1,61.4,62.4,63.2,63.8,64.3,64.6,64.8,65,65,65]
  line "Istwert T(t)"       [42.0,47.5,51.8,55.2,57.8,59.8,61.3,62.5,63.4,64.1,64.6,64.9,65,65]
```

---

### Sollwertverlauf im Kaltwasserbetrieb

#### PT1-Systemverhalten (τ = 3 min)
🔵 Setpoint
🟢 Value
🟠 Pid Setpoint
```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1F77B4, #FF7F0E, #00FF00, #FF0000"
---
xychart-beta
  title "Kaltwasser-Regelverhalten"

  x-axis "Zeit [min]" [0,1,2,3,4,5,6,7,8,9,10,11,12,13]
  y-axis "Temperatur [°C]" -10 --> 20

  line "Sollwert Sw(t)" [ -5,-5,-5,-5,-5,-5,-5,-5,-5,-5,-5,-5,-5,-5]
  line "PID-Sollwert"   [ 3.0,1.5,0.2,-1.0,-2.0,-3.0,-3.8,-4.4,-4.7,-4.9,-5.0,-5.0,-5.0,-5.0]
  line "Istwert T(t)"   [11.0,8.5,6.5,4.8,3.2,1.8,0.6,-0.6,-1.8,-3.0,-4.2,-5.0,-5.0,-5.0]
```

---

## Leistungsregelung mit stufenabhängigem PID-Regler

### Funktionsprinzip

Die Leistungsregelung basiert auf einem PID-Regler, dessen Ausgang dynamisch an die aktuell verfügbare Anlagenleistung skaliert wird.

Dabei berücksichtigt die Regelung:

* aktive Leistungsstufen,
* Zu- und Abschaltvorgänge,
* Rampenverzögerungen,
* Integralsperren,
* automatische Reskalierung bei Stufenwechseln.

---

### Aktivierung des PID-Reglers

Der PID-Regler wird nur aktiviert, wenn mindestens eine Leistungsstufe freigegeben ist.

Dadurch wird verhindert, dass der Regler integriert, obwohl keine Leistung verfügbar ist.

---

### Integralsperre

Der Integralanteil des PID-Reglers wird in folgenden Zuständen blockiert:

* beim Zuschalten einer Verdichterstufe,
* beim Abschalten einer Verdichterstufe,
* während einer aktiven Rampen- oder Zuschaltverzögerung.

### Ziel der Integralsperre

Die Integralsperre verhindert:

* Integrator-Windup,
* instabile Übergänge,
* starke Frequenzsprünge,
* Überschwinger beim Stufenwechsel.

Dadurch bleibt die Leistungsregelung stabil und kontinuierlich.

---

### Reskalierung des PID-Ausgangs

Beim Zuschalten weiterer Verdichter verändert sich die maximal verfügbare Anlagenleistung.

Um Leistungssprünge zu vermeiden, wird der aktuelle PID-Ausgang automatisch auf den neuen Leistungsbereich umgerechnet und übernommen.

### Ziel der Reskalierung

Die Reskalierung verhindert:

* abrupte Leistungsänderungen,
* starke Frequenzsprünge,
* instabile Regelzustände,
* Rücksprünge beim Zuschalten weiterer Verdichter.

Dadurch bleibt die Leistungsanforderung während des gesamten Stufenübergangs kontinuierlich erhalten.

---

## Verdichter-Leistungsaufteilung

### Stufenabhängige Frequenzregelung

Die Gesamtleistung der Anlage wird auf mehrere Verdichterstufen verteilt.

Jeder Verdichter arbeitet innerhalb eines definierten Leistungsbereichs mit variabler Frequenzregelung. Wird die maximale Frequenz eines Verdichters erreicht, wird die nächste Verdichterstufe zugeschaltet.

Dadurch entsteht ein kontinuierlicher Leistungsübergang ohne abrupte Lastsprünge.

---

## Prinzip der Leistungsaufteilung

### Ablauf

1. Der erste Verdichter startet mit der Mindestfrequenz.
2. Die Frequenz wird kontinuierlich erhöht.
3. Beim Erreichen der maximalen Frequenz wird die nächste Verdichterstufe zugeschaltet.
4. Der neu zugeschaltete Verdichter startet ebenfalls mit der Mindestfrequenz.
5. Die Gesamtleistung steigt kontinuierlich weiter an.

---

## Verdichterkennlinie

### Frequenzverlauf in Abhängigkeit von der Anlagenleistung

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1F77B4, #FF7F0E, #00FF00, #FF0000"
---
xychart-beta
  title "Verdichter-Frequenzverlauf über der Anlagenleistung"

  x-axis "Leistung [%]" [0,0,14.4,14.4,28.8,28.8,43.2,43.2,100]
  y-axis "Frequenz [Hz]" 0 --> 60

  line "Engine 1" [ 0,30,60,30]
  line "Engine 2" [ 0, 0, 0,30,45,30]
  line "Engine 3" [ 0, 0, 0, 0, 0,30,41,30]
  line "Engine 4" [ 0, 0, 0, 0, 0, 0, 0,30,60]
```

---
