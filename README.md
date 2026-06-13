# Frontend-Work-Analythinx
# Ability Platform – Frontend Contributions
Während meines Praktikums bei Analythinx wirkte ich an der Entwicklung von „Ability“ mit – einer AutoML-Plattform für die Erstellung und Verwaltung von Machine-Learning-Projekten.

Zu meinen Aufgaben gehörten:

- Frontend-Entwicklung mit React und TypeScript
- Implementierung von Funktionen
- UI/UX-Verbesserungen
- Formularvalidierung
- Optimierung der Datenverarbeitung
- Erweiterung von Machine-Learning-Workflows
- Fehlerbehebung und Refactoring

## Model / Method Refactoring

<img width="780" height="205" alt="Picture1" src="https://github.com/user-attachments/assets/edcca1a3-a968-4cff-a2f3-f5c4e9819ecb" />
<img width="1430" height="213" alt="Picture2" src="https://github.com/user-attachments/assets/ee95f4ff-a279-4378-9486-2c1c17f9c33c" />
<img width="468" height="137" alt="Picture3" src="https://github.com/user-attachments/assets/6dd7226e-b1ec-4b49-8341-f4b9ddec3e8a" />
<img width="1430" height="941" alt="Picture6" src="https://github.com/user-attachments/assets/fefb0124-1c86-4cb0-ab95-4e547d2e77b6" />
<img width="1430" height="941" alt="Picture5" src="https://github.com/user-attachments/assets/0847f527-cfa7-4de3-a92d-47b1c7020a5a" />
<img width="1430" height="766" alt="Picture4" src="https://github.com/user-attachments/assets/278ba860-11d9-44a6-9dda-4041318deeb0" />


Refactoring der Benutzeroberfläche zur Verbesserung der Konsistenz zwischen Machine-Learning-Methoden und Modellen.


## Form Validation
<img width="468" height="238" alt="Picture7" src="https://github.com/user-attachments/assets/1b26c394-c39b-4b68-883d-407c58a4b598" />
<img width="1430" height="641" alt="Picture8" src="https://github.com/user-attachments/assets/0919ce49-495a-43e6-b257-6f2554cbd334" />
<img width="780" height="310" alt="Picture10png" src="https://github.com/user-attachments/assets/f68782fc-f0f4-410a-bebe-4caba4889d2c" />

Implementierung einer Validierungslogik zur Sicherstellung einer Mindestanzahl von drei ausgewählten Spalten.

## Target Selection Workflow
<img width="780" height="420" alt="Picture11" src="https://github.com/user-attachments/assets/b4489620-b168-4f5e-a5ac-1290a68252f8" />
<img width="1430" height="825" alt="Picture12" src="https://github.com/user-attachments/assets/b0c29d26-0fa5-4d42-9432-8943ad9adfee" />
<img width="1430" height="825" alt="Picture13" src="https://github.com/user-attachments/assets/8f0b18e7-8a2a-4b1e-b32b-bebf83cda866" />
<img width="1430" height="840" alt="Picture15" src="https://github.com/user-attachments/assets/57314aa7-f983-4882-b248-dc9c137b566b" />

Analyse und Optimierung der Target-Auswahl für Classification- und Regression-Workflows.


## Data Processing Optimization
<img width="1430" height="690" alt="Picture19" src="https://github.com/user-attachments/assets/d2d750db-b9e0-4da7-96c5-e46d50ab887f" />
<img width="1430" height="660" alt="Picture17" src="https://github.com/user-attachments/assets/ddacbfe3-fcb8-45b7-a11f-1c77ef6fc09a" />
<img width="1430" height="791" alt="Picture16" src="https://github.com/user-attachments/assets/f05f6677-e7b5-455c-8938-3b0e924d9327" />

Implementierung einer performanten Filterlogik mit React useMemo zur Anzeige ausschließlich relevanter Datenspalten.

# Theme Management System

## Projektübersicht

Im Rahmen meiner Tätigkeit an der Ability-Plattform entwickelte ich ein vollständiges Theme-Management-System, das Benutzern die Möglichkeit bietet, zwischen Light Mode, Dark Mode und System Mode zu wechseln.

Neben der eigentlichen Implementierung des Theme-Systems lernte und verwendete ich zahlreiche React- und Frontend-Konzepte wie Context API, Custom Hooks, State Management, Conditional Rendering, Event Handling, Internationalisierung (i18n) und persistente Benutzereinstellungen.

---

# Verwendete Konzepte

## 1. Komponentenarchitektur

### Funktionale Komponenten

Für die Implementierung wurden mehrere wiederverwendbare React-Komponenten entwickelt:

* Dropdown.tsx
* DropdownListItem.tsx
* DropdownProvider.tsx
* NavbarExtraDropdownAuthenticated.tsx

### Wiederverwendbarkeit

Die Komponenten wurden so gestaltet, dass sie über Props konfiguriert werden können und mehrfach innerhalb der Anwendung eingesetzt werden können.

---

## 2. TypeScript Interfaces und Props

Zur Gewährleistung von Typsicherheit wurden mehrere Interfaces definiert.

### Beispiel

```tsx
interface DropdownProviderProps {
  children: React.ReactNode;
  visible?: boolean;
}
```

### Vorteile

* Verbesserte Wartbarkeit
* Höhere Codequalität
* Frühzeitige Fehlererkennung durch TypeScript

---

## 3. State Management mit React Hooks

Für die Verwaltung der Benutzerinteraktionen wurde useState verwendet.

### Beispiel

```tsx
type ShowTheme = "light" | "dark" | "system";

const [showTheme, setShowTheme] =
  useState<ShowTheme>(() => {
    const currentTheme =
      localStorage.getItem(Storage.THEME);

    if (!currentTheme) {
      return "system";
    }

    return currentTheme as ShowTheme;
  });
```

### Eingesetzte Zustände

* Dropdown geöffnet / geschlossen
* Aktives Theme
* Benutzerinteraktionen

---

## 4. React Context API

Zur globalen Verwaltung des Themes entwickelte ich einen eigenen Theme Context.

### Ziel

Vermeidung von Prop Drilling und zentrale Verwaltung aller Theme-bezogenen Funktionen.

### Code Snippet

```tsx
const ThemeContext =
  createContext<ThemeContextType | null>(null);

export function useTheme() {
  const themeContext =
    useContext(ThemeContext);

  if (!themeContext) {
    throw new Error(
      "useTheme must be used within a ThemeProvider"
    );
  }

  return themeContext;
}
```

### Vorteile

* Globaler Zugriff auf Theme-Daten
* Saubere Komponentenarchitektur
* Wiederverwendbarkeit

---

## 5. Entwicklung eines Custom Hooks

Für den Zugriff auf den Theme Context wurde ein eigener Hook implementiert.

### Beispiel

```tsx
const {
  isToggled,
  lightTheme,
  darkTheme,
  systemTheme,
  setIsToggled,
} = useTheme();
```

Dadurch können alle Komponenten bequem auf Theme-Funktionen zugreifen.

---

## 6. Event Handling

Zur Verarbeitung von Benutzerinteraktionen wurden eigene Event-Handler entwickelt.

### Beispiel

```tsx
function handleShowLightTheme() {
  lightTheme();
  setShowTheme("light");
}

function handleShowDarkTheme() {
  darkTheme();
  setShowTheme("dark");
}

function handleShowSystemTheme() {
  systemTheme();
  setShowTheme("system");
}
```

### Aufgaben

* Theme wechseln
* State aktualisieren
* UI dynamisch anpassen

---

## 7. Dropdown-System Entwicklung

Zusätzlich entwickelte ich eine eigene Dropdown-Struktur für die Theme-Auswahl.

### Dropdown Provider

```tsx
export const DropdownProvider:
React.FC<DropdownProviderProps> = ({
  children,
  visible,
}) => {
  return visible
    ? (
      <div style={{ marginLeft: "20px" }}>
        {children}
      </div>
    )
    : null;
};
```

### Funktionen

* Dynamisches Ein- und Ausblenden
* Wiederverwendbare Architektur
* Bedingtes Rendering

---

## 8. Conditional Rendering

Zur dynamischen Darstellung von Komponenten wurde Conditional Rendering eingesetzt.

### Beispiel

```tsx
return visible
  ? <div>{children}</div>
  : null;
```

### Verwendung

* Dropdown-Menüs
* Theme-Auswahl
* Statusanzeigen

---

## 9. Integration von FontAwesome

Für die visuelle Benutzerführung wurden FontAwesome-Icons integriert.

### Beispiele

```tsx
icon={solid("sun")}
icon={solid("moon")}
icon={solid("adjust")}
icon={solid("brush")}
```

Verwendete Icons:

* Light Mode
* Dark Mode
* System Mode
* Theme Menü

---

## 10. Internationalisierung (i18n)

Die Anwendung unterstützt mehrere Sprachen.

### Beispiel

```tsx
<span>{t("light-mode")}</span>
```

### Umsetzung

* JSON-basierte Übersetzungsdateien
* Dynamische Sprachumschaltung
* Mehrsprachige Benutzeroberfläche

---

## 11. Local Storage Integration

Benutzereinstellungen werden dauerhaft gespeichert.

### Beispiel

```tsx
localStorage.setItem(
  Storage.THEME,
  "dark"
);
```

### Vorteile

* Persistente Einstellungen
* Verbesserte Benutzererfahrung
* Speicherung über Browser-Sitzungen hinweg

---

## 12. Unterstützung des System Themes

Die Anwendung erkennt automatisch die Systemeinstellungen des Benutzers.

### Beispiel

```tsx
window.matchMedia(
  "(prefers-color-scheme: dark)"
);
```

### Funktionen

* Automatische Theme-Erkennung
* Dynamische Aktualisierung
* Synchronisation mit Betriebssystemeinstellungen

---

## 13. React useEffect

Für Initialisierung und Synchronisation wurde useEffect eingesetzt.

### Beispiel

```tsx
useEffect(() => {
  const currentTheme =
    localStorage.getItem(Storage.THEME);

  if (currentTheme) {
    setTheme(currentTheme as Theme);
  }
}, []);
```

### Aufgaben

* Initialisierung des Themes
* Event Listener Registrierung
* Synchronisation mit Local Storage

---

## 14. React Router

Für Navigation und Routing wurden React Router Hooks verwendet.

### Verwendete Hooks

* useNavigate()
* useLocation()

### Aufgaben

* Navigation innerhalb der Anwendung
* Zugriff auf aktuelle Routeninformationen

---

## 15. API-Konfiguration

API-Endpunkte wurden über Umgebungsvariablen konfiguriert.

### Vorteile

* Sichere Konfiguration
* Flexible Deployment-Prozesse
* Trennung von Entwicklungs- und Produktionsumgebungen

---

# CSS Refactoring

## Problem

Nach der Implementierung des Theme-Systems wurden Logos und Dateisymbole beim Wechsel zum Dark Mode nicht korrekt dargestellt.

---

## Analyse

Die ursprüngliche Implementierung verwendete:

```css
@media (prefers-color-scheme: dark)
```

Dadurch reagierten bestimmte Komponenten nicht auf den benutzerdefinierten Theme-Switcher.

---

## Lösung

Die vorhandenen Dark-Mode-Regeln wurden in data-theme-basierte CSS-Regeln migriert.

### Beispiel

```css
:root[data-theme="dark"]
.glow-with-white {
  filter:
    drop-shadow(
      0 0 0.2rem white
    );
}
```

Anschließend wurden die ursprünglichen media-query-Regeln entfernt.

---

## Ergebnis

* Vollständige Unterstützung von Light Mode
* Vollständige Unterstützung von Dark Mode
* Unterstützung von System Mode
* Konsistente Darstellung aller UI-Komponenten
* Verbesserte Wartbarkeit des CSS-Codes

---

# Verwendete Technologien

* React
* TypeScript
* Context API
* Custom Hooks
* useState
* useEffect
* React Router
* Local Storage
* CSS
* FontAwesome
* i18n
* TypeScript Interfaces

---

# Erlernte Software-Engineering-Konzepte

* Komponentenarchitektur
* Wiederverwendbare Komponenten
* Globales State Management
* Context API
* Custom Hooks
* Event Handling
* Conditional Rendering
* Theme Management
* Persistente Benutzereinstellungen
* Internationalisierung (i18n)
* Frontend Refactoring
* Clean Code Prinzipien
* Wartbarkeit und Skalierbarkeit von React-Anwendungen

