# Product Requirements Document (PRD)

## VibeTravels MVP

---

## 1. Executive Summary

**Product Name:** VibeTravels  
**Version:** 1.0 MVP

VibeTravels to webowa aplikacja, która rozwiązuje problem trudnego planowania angażujących wycieczek dla młodych ludzi. Wykorzystując technologię AI, aplikacja zamienia proste notatki o celach podróży na szczegółowe, spersonalizowane plany wycieczek z harmonogramem dzień po dniu i rozpisanymi kosztami.

**Kluczowe wartości:**

- Szybkie generowanie planów wycieczek (10-30 sekund)
- Personalizacja oparta na preferencjach użytkownika
- Dedykowane dla par i grup znajomych ze studenckim budżetem
- Całkowicie darmowy MVP

---

## 2. Problem Statement

### 2.1 Główny Problem

Planowanie ciekawych i angażujących wycieczek jest czasochłonne i przytłaczające, szczególnie dla młodych ludzi z ograniczonym budżetem. Wymaga to:

- Researchu atrakcji i miejsc
- Optymalizacji tras i czasu
- Kalkulacji kosztów
- Uwzględnienia preferencji grupy
- Znajomości lokalnych możliwości

### 2.2 Target Audience Pain Points

- **Brak czasu:** Studenci i młodzi profesjonaliści nie mają czasu na szczegółowe planowanie
- **Przytłoczenie opcjami:** Za dużo możliwości, trudno wybrać co warto zobaczyć
- **Budżetowe ograniczenia:** Potrzeba planów dostosowanych do ograniczonego budżetu
- **Brak lokalnej wiedzy:** Niewiedza o ukrytych perełkach i lokalnych atrakcjach
- **Koordynacja grupy:** Trudność w uwzględnieniu preferencji wszystkich uczestników

---

## 3. Goals & Success Metrics

### 3.1 Product Goals

1. Umożliwić szybkie tworzenie szczegółowych planów wycieczek
2. Zapewnić personalizację opartą na preferencjach użytkownika
3. Zbudować bazę zaangażowanych użytkowników testujących MVP
4. Zebrać feedback dla future iterations

### 3.2 Success Metrics (KPIs)

| Metryka                          | Target   | Timeframe   | Pomiar             |
| -------------------------------- | -------- | ----------- | ------------------ |
| Wypełnione profile użytkowników  | 90%      | 6 miesięcy  | Supabase Analytics |
| Użytkownicy z 3+ planami rocznie | 75%      | 12 miesięcy | Event tracking     |
| Retention D7                     | > 40%    | Ongoing     | Cohort analysis    |
| Sukces generowania planów        | > 95%    | Ongoing     | Error logs         |
| Średni czas do pierwszego planu  | < 10 min | Ongoing     | Event timestamps   |

### 3.3 Business Objectives

- Zebrać minimum 100 aktywnych użytkowników w pierwszym miesiącu
- Osiągnąć < $500 miesięcznych kosztów OpenAI w MVP
- Zebrac feedback od 50+ użytkowników dla iteracji v2

---

## 4. User Personas

### Persona 1: "Student Anna"

**Demografia:**

- Wiek: 21
- Status: Studentka 3 roku
- Dochód: 500-800 PLN/miesiąc (kieszonkowe + part-time)

**Charakterystyka:**

- Planuje weekendowe wycieczki z koleżankami 3-4 razy w roku
- Ograniczony budżet, szuka tanich ale ciekawych opcji
- Używa głównie laptopa w domu/akademiku
- Tech-savvy, otwarta na nowe rozwiązania

**Pain Points:**

- Brak czasu na research między zajęciami
- Trudność w znalezieniu atrakcji w budżecie
- Koordynacja preferencji grupy znajomych

**Goals:**

- Szybko znaleźć ciekawe miejsca do odwiedzenia
- Zmieścić się w budżecie 50-100€/dzień
- Znaleźć mix kultury, jedzenia i rozrywki

### Persona 2: "Młody Profesjonalista Tomek"

**Demografia:**

- Wiek: 25
- Status: Junior developer
- Dochód: 6000-8000 PLN/miesiąc

**Charakterystyka:**

- Planuje dłuższe wycieczki (4-7 dni) z partnerką 2-3 razy w roku
- Ma więcej budżetu niż czasu
- Pracuje remote, często z laptopa
- Ceni efektywność i optymalizację

**Pain Points:**

- Brak czasu na szczegółowe planowanie
- Chce "wycisnąć maximum" z każdego dnia wycieczki
- Potrzebuje wszystkiego w jednym miejscu

**Goals:**

- Zoptymalizować plan żeby zobaczyć jak najwięcej
- Dostać gotowy plan bez godzin researchu
- Uwzględnić preferencje swoje i partnerki

---

## 5. Features & Requirements (MoSCoW)

### 5.1 MUST HAVE (MVP Core)

#### F1: Autentykacja użytkownika

**Opis:** Prosty system kont z email + hasło  
**Requirements:**

- Rejestracja z email i hasłem (min 8 znaków)
- Login z email i hasłem
- Logout
- Wykorzystanie Supabase Auth
- Brak weryfikacji email w MVP
- Brak funkcji "Forgot password" w MVP (nice-to-have)

**Acceptance Criteria:**

- Użytkownik może założyć konto w < 1 minucie
- Po rejestracji automatyczny login

---

#### F2: Profil użytkownika z preferencjami

**Opis:** Strona profilu do zapisywania domyślnych preferencji turystycznych  
**Requirements:**

**Pola profilu:**

1. **Typ aktywności** (multi-select checkboxes):
   - Kultura i historia
   - Przyroda i outdoor
   - Rozrywka i nightlife
   - Lokalne jedzenie
   - Sport i aktywność
   - Shopping
2. **Budżet** (radio buttons):
   - Niski (< 50€/dzień)
   - Średni (50-100€/dzień)
   - Wyższy (100-200€/dzień)
   - Premium (> 200€/dzień)
3. **Tempo podróży** (radio buttons):
   - Relaks (2-3 aktywności/dzień)
   - Umiarkowane (4-5 aktywności/dzień)
   - Intensywne (6+ aktywności/dzień)
4. **Accessibility requirements** (checkbox + textarea):
   - Checkbox: "Wymagania dostępności dla osób niepełnosprawnych"
   - Textarea: Opis wymagań (max 200 znaków)

**Behavior:**

- Domyślne wartości dla nowego użytkownika:
  - Wszystkie typy aktywności: zaznaczone
  - Budżet: Średni
  - Tempo: Umiarkowane
  - Accessibility: nie zaznaczone

**Acceptance Criteria:**

- Użytkownik może zapisać preferencje w < 2 minuty
- Preferencje persists w bazie danych
- Preferencje są używane jako domyślne przy tworzeniu wycieczki
- Banner "Wypełnij swój profil, aby poprawić jakość planów" widoczny dla użytkowników z defaultowymi wartościami

---

#### F3: CRUD Wycieczek (notatek)

**Opis:** Tworzenie, przeglądanie, edycja i usuwanie notatek o wycieczkach

**F3.1: Tworzenie wycieczki**

**Formularz z polami:**

1. **Miejsce** (text input)

   - Required
   - 2-100 znaków
   - Placeholder: "np. Kraków, Barcelona, Praga"

2. **Data rozpoczęcia** (date picker)

   - Required
   - Min: dzisiaj
   - Format: DD/MM/YYYY

3. **Data zakończenia** (date picker)

   - Required
   - Min: data rozpoczęcia + 1 dzień
   - Max: data rozpoczęcia + 14 dni
   - Auto-kalkulacja liczby dni

4. **Liczba osób** (number input)

   - Required
   - Min: 1, Max: 20
   - Default: 2

5. **Budżet na dzień** (number input + currency select)

   - Required
   - Min: 10, Max: 5000
   - Default: wartość z profilu
   - Currency: EUR (fixed dla MVP)
   - Display: z symbolem €

6. **Typ aktywności** (multi-select checkboxes)

   - Default: wartości z profilu
   - Te same opcje co w profilu
   - Override profilu

7. **Tempo podróży** (radio buttons)

   - Default: wartość z profilu
   - Te same opcje co w profilu

8. **Accessibility requirements** (checkbox + textarea)

   - Default: wartość z profilu
   - Max 200 znaków

9. **Opis** (textarea)
   - Optional
   - Max 500 znaków
   - Character counter pokazujący pozostałe znaki
   - Placeholder: "Dodatkowe uwagi: co chcesz zobaczyć, czego uniknąć, specjalne preferencje..."

**Validation:**

- Real-time validation przy blur
- Wiadomości błedów pod każdym polem
- Przycisk "Utwórz wycieczkę" disabled dopóki formularz zawiera błedy

**Acceptance Criteria:**

- Formularz ładuje się z wartościami domyślnymi z profilu
- Walidacja działa w czasie rzeczywistym
- Po zapisaniu przekieruj do listy wycieczek z toast "Wycieczka utworzona!"

**F3.2: Lista wycieczek**

**Layout:**

- Card-based grid (2-3 kolumny na 1080p)
- Sortowanie: najnowsze na górze
- Floating action button "+" (bottom-right, sticky)

**Każda karta zawiera:**

- Miejsce (heading)
- Daty (DD/MM/YYYY - DD/MM/YYYY)
- Liczba dni
- Liczba osób (ikona + liczba)
- Budget total
- Status: "Brak planu" vs "Ma plan"
- Przycisk "Zobacz" / "Generuj plan"
- Menu (3 dots): Edytuj, Usuń

**Search bar:**

- Filtruje po nazwie miejsca
- Real-time filtering
- Placeholder: "Szukaj po miejscu..."

**Empty state:**

- Wielka ilustracja (travel themed)
- Heading: "Zacznij planować swoją pierwszą wycieczkę"
- Duży CTA button: "Utwórz wycieczkę"

**Acceptance Criteria:**

- Lista ładuje się w < 2 sekundy
- Search działa w czasie rzeczywistym
- Karty są klikalne i prowadzą do szczegółów
- FAB jest zawsze widoczny

**F3.3: Edycja wycieczki**

**Behavior:**

- Ten sam formularz co przy tworzeniu
- Pre-filled z istniejącymi danymi
- Przycisk: "Zapisz zmiany"
- Warning jeśli wycieczka ma już wygenerowany plan: "Edycja wycieczki nie zmieni istniejącego planu. Możesz wygenerować nowy plan po zapisaniu."

**Acceptance Criteria:**

- Dane zapisują się poprawnie
- Toast: "Wycieczka zaktualizowana"
- Redirect do listy wycieczek

**F3.4: Usuwanie wycieczki**

**Flow:**

- Przycisk "Usuń" w menu karty
- Modal z potwierdzeniem:
  - Heading: "Czy na pewno chcesz usunąć tę wycieczkę?"
  - Content: "[Miejsce], [Daty]"
  - Checkbox: "Rozumiem, że usunięcie wycieczki usunie też wszystkie wygenerowane plany (X)"
  - Buttons: "Anuluj" (secondary), "Usuń" (danger, disabled dopóki checkbox unchecked)

**Acceptance Criteria:**

- Modal nie pozwala usunąć bez zaznaczenia checkbox
- Po usunięciu toast: "Wycieczka usunięta"
- Lista odświeża się automatycznie

---

#### F4: Generowanie planu przez AI

**Opis:** Integracja z OpenAI GPT-4-turbo do generowania szczegółowych planów

**F4.1: Trigger generowania**

- Przycisk "Generuj plan" na karcie wycieczki (jeśli brak planu)
- Przycisk "Wygeneruj ponownie" w widoku planu (jeśli plan istnieje)

**F4.2: Loading state**

- Full-screen overlay z animacją
- Rotating messages (zmiana co 5 sekund):
  1. "Analizuję Twoje preferencje..."
  2. "Szukam najciekawszych miejsc..."
  3. "Tworzę harmonogram..."
  4. "Optymalizuję Twój plan..."
- Progress bar (fake progress, animacja)
- Brak możliwości cancel w MVP

**F4.3: OpenAI Configuration**

**Model:** GPT-4-turbo  
**Parameters:**

- `max_tokens: 4000`
- `temperature: 0.7`
- `response_format: { "type": "json_object" }`

**System Prompt:**

```
Jesteś ekspertem w planowaniu wycieczek dla młodych ludzi z ograniczonym budżetem.
Tworzysz szczegółowe, realistyczne plany wycieczek, które:
- Maksymalizują wartość w ramach budżetu
- Uwzględniają preferencje dotyczące typu aktywności
- Są dostosowane do tempa podróży
- Zawierają ukryte perełki i lokalne rekomendacje
- Respektują wymagania dostępności jeśli są podane

Zawsze zwracaj plan w formacie JSON zgodnym z podanym schematem.
```

**User Prompt Structure (JSON):**

```json
{
  "destination": "string",
  "startDate": "YYYY-MM-DD",
  "endDate": "YYYY-MM-DD",
  "numberOfDays": number,
  "numberOfPeople": number,
  "budgetPerDay": number,
  "currency": "EUR",
  "activityTypes": ["string"],
  "travelPace": "string",
  "accessibilityRequirements": "string",
  "additionalNotes": "string"
}
```

**Expected Response Schema:**

```json
{
  "tripSummary": {
    "destination": "string",
    "totalDays": number,
    "totalCost": number,
    "currency": "string"
  },
  "days": [
    {
      "dayNumber": number,
      "date": "YYYY-MM-DD",
      "activities": [
        {
          "time": "HH:MM",
          "name": "string",
          "description": "string",
          "estimatedCost": number,
          "location": "string",
          "accessibilityInfo": "string"
        }
      ],
      "dailyTotal": number
    }
  ]
}
```

**F4.4: Rate Limiting**

- Max 3 plany na użytkownika dziennie
- Max 20 planów total na użytkownika (lifetime dla MVP)
- Po osiągnięciu limitu dziennego:
  - Toast error: "Osiągnąłeś dzienny limit generowania planów (3/3). Spróbuj ponownie jutro!"
  - Disable przycisk "Generuj plan" z tooltipem
- Po osiągnięciu limitu total:
  - Modal: "Osiągnąłeś maksymalną liczbę planów dla wersji MVP. Śledź nas dla aktualizacji o pełnej wersji!"

**F4.5: Error Handling**

**Typy błędów:**

1. **OpenAI Timeout (> 30s)**

   - Message: "Generowanie trwa dłużej niż zwykle. Spróbuj ponownie."
   - Button: "Spróbuj ponownie"
   - Log do error_logs

2. **OpenAI API Error**

   - Message: "Wystąpił problem z generowaniem planu. Spróbuj ponownie za chwilę."
   - Button: "Spróbuj ponownie"
   - Log do error_logs

3. **Malformed Response**

   - Retry automatycznie (max 2 retries)
   - Jeśli fail: message jak w API Error
   - Log do error_logs z response body

4. **Supabase Error**
   - Message: "Serwis tymczasowo niedostępny. Spróbuj ponownie później."
   - Log do console (cannot log do DB)

**Acceptance Criteria:**

- Generowanie zajmuje 10-30 sekund
- Success rate > 95%
- Wszystkie błędy są logowane
- Użytkownik zawsze dostaje feedback

---

#### F5: Wyświetlanie wygenerowanego planu

**Opis:** Czytelny, przyjazny interfejs do przeglądania wygenerowanego planu

**F5.1: Layout Structure**

**Górna sekcja (Summary Header):**

- Heading: [Miejsce]
- Daty: [DD/MM/YYYY - DD/MM/YYYY]
- Liczba dni badge
- Total koszt (duży, wyróżniony)
- Liczba osób
- Przycisk "Wygeneruj ponownie" (secondary button, top-right)

**Timeline Navigation (Sticky):**

- Horizontal tabs: "Dzień 1", "Dzień 2", etc.
- Click scrolluje do sekcji
- Active tab highlighted

**Days Accordion:**

- Każdy dzień jako accordion item
- Default: Dzień 1 rozwinięty, reszta zwinięta
- Heading każdego dnia: "Dzień X - [Data] - [Daily Total]€"

**Activity Cards (wewnątrz accordiona):**

```
┌────────────────────────────────┐
│ 🕐 09:00                       │
│ ─────────────────────────────  │
│ Nazwa Aktywności          15€  │
│ Lokalizacja: Nazwa miejsca     │
│ Opis aktywności...             │
│ ♿ Accessibility info           │
└────────────────────────────────┘
```

**Każda karta zawiera:**

- Czas (ikona zegara + HH:MM)
- Nazwa aktywności (bold)
- Koszt (right-aligned)
- Lokalizacja
- Opis
- Accessibility info (jeśli applicable)

**Footer:**

- Przycisk "Wróć do wycieczek"

**Acceptance Criteria:**

- Plan ładuje się w < 1 sekundzie
- Sticky navigation działa smoothly
- Accordion animations są płynne (< 300ms)
- Layout jest czytelny i scannable
- Print-friendly (basic CSS)

---

### 5.2 SHOULD HAVE (Nice-to-Have dla MVP)

#### F6: Forgot Password

- Link "Zapomniałeś hasła?" na stronie logowania
- Reset przez email (Supabase Auth)

#### F7: Onboarding Flow

- Welcome modal po pierwszej rejestracji
- Quick tour (3-step): "Ustaw preferencje → Utwórz wycieczkę → Generuj plan"
- Możliwość skip

#### F8: Toast Notifications

- Sukces: zielone
- Error: czerwone
- Info: niebieskie
- Auto-dismiss po 5 sekundach

---

### 5.3 COULD HAVE (Post-MVP, v2)

- Edycja wygenerowanego planu (drag & drop aktywności)
- Export planu do PDF
- Share plan przez link (read-only, bez logowania)
- Ocenianie planów (thumbs up/down)
- Zapisywanie ulubionych miejsc
- Integracja z Google Places API (autocomplete dla miejsc)
- Miniatura mapy w karcie wycieczki
- Mobile app (iOS/Android)
- Multi-language support

---

### 5.4 WON'T HAVE (Out of Scope)

- Współdzielenie planów między kontami
- Analiza zdjęć miejsc
- Booking integracje (hotele, loty)
- Social features (komentarze, follows)
- Real-time collaboration
- Advanced logistics (transport routing)
- Revenue features (pricing tiers, monetization)

---

## 6. Technical Architecture

### 6.1 Tech Stack

> **Szczegółowa dokumentacja tech stack znajduje się w: [tech-stack.md](./tech-stack.md)**

**Podsumowanie:**

- **Frontend:** Astro 5.x + React islands + Tailwind 4 + DaisyUI
- **Backend:** Astro API Endpoints + Supabase (Auth, PostgreSQL)
- **AI:** Multi-model access (OpenAI, Anthropic, Google)
- **Analytics:** Supabase Analytics + Plausible
- **CI/CD & Hosting:** GitHub Actions + DigitalOcean (Docker)

---

### 6.2 Database Schema

**users table** (Supabase Auth auto-created)

```sql
- id: uuid (PK)
- email: string
- created_at: timestamp
- updated_at: timestamp
```

**user_profiles table**

```sql
- id: uuid (PK, FK to users.id)
- activity_types: text[] (array of strings)
- budget_preference: string (enum: low, medium, high, premium)
- travel_pace: string (enum: relax, moderate, intensive)
- accessibility_required: boolean
- accessibility_notes: text
- profile_completed: boolean
- created_at: timestamp
- updated_at: timestamp
```

**trips table**

```sql
- id: uuid (PK)
- user_id: uuid (FK to users.id)
- destination: string
- start_date: date
- end_date: date
- number_of_days: integer
- number_of_people: integer
- budget_per_day: decimal
- currency: string (default: 'EUR')
- activity_types: text[]
- travel_pace: string
- accessibility_required: boolean
- accessibility_notes: text
- description: text
- created_at: timestamp
- updated_at: timestamp
```

**trip_plans table**

```sql
- id: uuid (PK)
- trip_id: uuid (FK to trips.id, ON DELETE CASCADE)
- plan_data: jsonb (full plan structure)
- generated_at: timestamp
- generation_time_ms: integer
- openai_tokens_used: integer
- openai_cost: decimal
```

**rate_limits table**

```sql
- id: uuid (PK)
- user_id: uuid (FK to users.id)
- plans_today: integer
- plans_total: integer
- last_plan_date: date
- created_at: timestamp
- updated_at: timestamp
```

**error_logs table**

```sql
- id: uuid (PK)
- user_id: uuid (FK to users.id, nullable)
- error_type: string
- error_message: text
- error_context: jsonb
- created_at: timestamp
```

**analytics_events table**

```sql
- id: uuid (PK)
- user_id: uuid (FK to users.id, nullable)
- event_name: string
- event_data: jsonb
- created_at: timestamp
```

### 6.3 API Endpoints

**Authentication (Supabase handled)**

- `POST /auth/signup`
- `POST /auth/login`
- `POST /auth/logout`

**User Profile**

- `GET /api/profile` - Get current user profile
- `PUT /api/profile` - Update user profile

**Trips**

- `GET /api/trips` - List all trips for current user
- `POST /api/trips` - Create new trip
- `GET /api/trips/[id]` - Get trip details
- `PUT /api/trips/[id]` - Update trip
- `DELETE /api/trips/[id]` - Delete trip

**Plans**

- `POST /api/plans/generate` - Generate plan for trip
- `GET /api/plans/[id]` - Get plan details

**Rate Limiting**

- `GET /api/rate-limit` - Check current user rate limit status

**Analytics**

- `POST /api/analytics/event` - Track custom event

---

### 6.4 File Structure

```
src/
├── pages/
│   ├── index.astro                 # Landing/marketing page
│   ├── login.astro                 # Login page
│   ├── register.astro              # Registration page
│   ├── profile.astro               # User profile page
│   ├── trips/
│   │   ├── index.astro             # Trips list
│   │   ├── new.astro               # Create trip form
│   │   ├── [id]/
│   │   │   ├── edit.astro          # Edit trip
│   │   │   └── plan.astro          # View plan
│   └── api/
│       ├── profile.ts
│       ├── trips/
│       │   ├── index.ts
│       │   ├── [id].ts
│       │   └── delete.ts
│       ├── plans/
│       │   ├── generate.ts
│       │   └── [id].ts
│       └── analytics/
│           └── event.ts
├── components/
│   ├── ui/                         # Reusable UI components
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Card.tsx
│   │   ├── Modal.tsx
│   │   └── Toast.tsx
│   ├── trips/
│   │   ├── TripCard.tsx
│   │   ├── TripForm.tsx
│   │   └── TripList.tsx
│   ├── plans/
│   │   ├── PlanView.tsx
│   │   ├── DayAccordion.tsx
│   │   ├── ActivityCard.tsx
│   │   └── LoadingState.tsx
│   └── layout/
│       ├── Header.tsx
│       ├── Footer.tsx
│       └── Navigation.tsx
├── lib/
│   ├── supabase.ts                 # Supabase client
│   ├── openai.ts                   # OpenAI client & prompts
│   ├── utils.ts                    # Helper functions
│   ├── validation.ts               # Zod schemas
│   └── analytics.ts                # Analytics helpers
├── styles/
│   └── global.css
└── types/
    └── index.ts                    # TypeScript types
```

---

### 6.5 Security Considerations

**Authentication:**

- Supabase Row Level Security (RLS) policies
- JWT-based session management
- Secure httpOnly cookies

**API Protection:**

- All API endpoints verify authentication
- Rate limiting implemented
- Input validation with Zod
- SQL injection prevention (Supabase parameterized queries)

**OpenAI API:**

- API key stored in environment variables
- Never exposed to client
- Rate limiting to prevent abuse

**Data Privacy:**

- Minimal data collection
- No PII beyond email (encrypted by Supabase)
- GDPR-compliant data handling

---

## 7. User Flows

### 7.1 First-Time User Flow

```
1. User visits vibtravels.com
   ↓
2. Clicks "Zarejestruj się"
   ↓
3. Fills email + password → "Utwórz konto"
   ↓
4. Auto-login → Redirect to /profile
   ↓
5. Welcome message: "Witaj w VibeTravels! Zacznij od ustawienia swoich preferencji"
   ↓
6. Fills profile form (2 min) → "Zapisz"
   ↓
7. Redirect to /trips
   ↓
8. Empty state with CTA: "Zacznij planować swoją pierwszą wycieczkę"
   ↓
9. Clicks "Utwórz wycieczkę"
   ↓
10. Fills trip form (pre-filled with profile defaults) → "Utwórz wycieczkę"
    ↓
11. Redirect to /trips → sees new trip card
    ↓
12. Clicks "Generuj plan"
    ↓
13. Loading state (10-30s)
    ↓
14. Redirect to /trips/[id]/plan
    ↓
15. Views generated plan ✓
```

**Target time:** < 10 minutes from registration to first plan

---

### 7.2 Returning User Flow

```
1. User visits vibtravels.com
   ↓
2. Clicks "Zaloguj się"
   ↓
3. Enters email + password → "Zaloguj"
   ↓
4. Redirect to /trips (list of existing trips)
   ↓
5. Options:
   a) Click trip card → view existing plan
   b) Click "+" FAB → create new trip
   c) Search trips by destination
   d) Edit existing trip → regenerate plan
```

---

### 7.3 Plan Generation Flow (Detailed)

```
User on trip card → Clicks "Generuj plan"
  ↓
Check rate limits:
  - Today: < 3 plans? ✓
  - Total: < 20 plans? ✓
  ↓
Show loading overlay with animated messages
  ↓
Backend: Prepare OpenAI request
  - Fetch trip data
  - Fetch user preferences
  - Build prompt
  ↓
Call OpenAI API (GPT-4-turbo)
  - Timeout: 30s
  - Retries: 2
  ↓
Success?
  YES:                           NO:
  ↓                              ↓
  Parse JSON response            Show error message
  ↓                              "Wystąpił problem..."
  Validate schema                Button: "Spróbuj ponownie"
  ↓                              Log error
  Save to trip_plans table       ↓
  ↓                              User clicks retry
  Update rate_limits             → Loop back to "Call OpenAI"
  ↓
  Log analytics event
  ↓
  Redirect to /trips/[id]/plan
  ↓
  Display plan ✓
```

---

## 8. UI/UX Guidelines

### 8.1 Design Principles

1. **Clarity over cleverness** - UI powinien być intuicyjny
2. **Speed matters** - wszystko < 2s load time
3. **Friendly & casual** - ton komunikacji dostosowany do młodej grupy
4. **Desktop-first** - MVP designed dla 1080p screens
5. **Accessibility basics** - kontrast, font sizes, keyboard navigation

### 8.2 Color Palette (Suggested)

- Primary: #3B82F6 (blue)
- Secondary: #8B5CF6 (purple)
- Success: #10B981 (green)
- Error: #EF4444 (red)
- Warning: #F59E0B (orange)
- Neutral: Gray scale

### 8.3 Typography

- Headings: Inter or Poppins (bold)
- Body: Inter or System UI
- Sizes: 16px base, 14px small, 20px+ headings

### 8.4 Spacing & Layout

- Max content width: 1200px
- Card padding: 24px
- Gap between elements: 16px
- Section margins: 48px

---

## 9. Timeline & Milestones

**Total Duration:** 6-8 tygodni  
**Team:** 1 developer + AI assistance

### Phase 1: Foundation (Week 1-2)

**Deliverables:**

- [ ] Project setup (Astro + Tailwind + Supabase)
- [ ] Database schema implementation
- [ ] Authentication flow (login/register/logout)
- [ ] Basic routing structure
- [ ] UI component library (buttons, inputs, cards)

**Milestone:** User can register, login, logout

---

### Phase 2: Core Features (Week 3-4)

**Deliverables:**

- [ ] User profile page + CRUD
- [ ] Trip creation form with validation
- [ ] Trips list view with cards
- [ ] Trip edit/delete functionality
- [ ] Empty states

**Milestone:** User can manage trips without AI

---

### Phase 3: AI Integration (Week 5)

**Deliverables:**

- [ ] OpenAI API integration
- [ ] Prompt engineering & testing
- [ ] Plan generation endpoint
- [ ] Loading states & animations
- [ ] Error handling
- [ ] Rate limiting implementation

**Milestone:** User can generate plans with AI

---

### Phase 4: Plan Display & Polish (Week 6)

**Deliverables:**

- [ ] Plan view UI (accordion, cards)
- [ ] Sticky navigation
- [ ] Toast notifications
- [ ] Analytics implementation
- [ ] Error logging
- [ ] UI polish & animations

**Milestone:** Full end-to-end flow works

---

### Phase 5: Testing & Launch (Week 7-8)

**Deliverables:**

- [ ] Manual testing (wszystkie flows)
- [ ] Bug fixes
- [ ] Performance optimization
- [ ] SEO basics (meta tags)
- [ ] Deployment to production
- [ ] Documentation
- [ ] Soft launch z 10-20 beta users

**Milestone:** MVP live in production

---

## 10. Risks & Mitigation

### Risk 1: OpenAI Costs Exceed Budget

**Probability:** Medium  
**Impact:** High  
**Mitigation:**

- Implement strict rate limiting (3/day, 20 total)
- Monitor costs daily in first week
- Use GPT-4-turbo (cheaper than GPT-4)
- Set OpenAI organization spending limits
- Consider GPT-3.5-turbo fallback for post-MVP

---

### Risk 2: Poor Quality AI Plans

**Probability:** Medium  
**Impact:** High  
**Mitigation:**

- Extensive prompt testing przed launch (10-15 examples)
- A/B test different prompts
- Collect user feedback (informal for MVP)
- Iterate on system prompt based on results
- Have manual review process for first 50 plans

---

### Risk 3: Timeline Slippage (Solo Developer)

**Probability:** High  
**Impact:** Medium  
**Mitigation:**

- Use AI coding assistants (Cursor, GitHub Copilot)
- Leverage Supabase for auth/DB (no custom backend)
- Use UI component libraries (shadcn/ui)
- Cut nice-to-haves if behind schedule
- Focus on core flow first, polish later

---

### Risk 4: Low User Adoption

**Probability:** Medium  
**Impact:** Medium  
**Mitigation:**

- Start with friends & family as beta testers
- Gather feedback early and iterate
- Simple onboarding flow
- Clear value proposition on landing page
- Consider small marketing push (Reddit, FB groups)

---

### Risk 5: Supabase Free Tier Limits

**Probability:** Low  
**Impact:** Medium  
**Mitigation:**

- Monitor usage in Supabase dashboard
- Free tier: 500MB DB, 1GB file storage, 2GB bandwidth
- Sufficient for MVP (~100 users)
- Plan upgrade path if needed ($25/month)

---

## 11. Success Criteria & Launch Checklist

### Pre-Launch Checklist

- [ ] All core features working (F1-F5)
- [ ] Tested on Chrome, Firefox, Safari
- [ ] Mobile responsive (basic - 768px+)
- [ ] Error handling dla wszystkich flows
- [ ] Analytics tracking implemented
- [ ] OpenAI rate limiting working
- [ ] SSL certificate active
- [ ] Privacy policy page (basic)
- [ ] Terms of service page (basic)
- [ ] Meta tags dla SEO
- [ ] Favicon & branding

### Week 1 Post-Launch

- [ ] Monitor error logs daily
- [ ] Track OpenAI costs
- [ ] Check analytics (registrations, plans generated)
- [ ] Collect informal user feedback
- [ ] Fix critical bugs

### Month 1 Success Criteria

- [ ] 50-100 registered users
- [ ] 200+ plans generated
- [ ] < $300 OpenAI costs
- [ ] 95%+ plan generation success rate
- [ ] 30%+ D7 retention

### Month 6 Success Criteria

- [ ] 90% users with completed profiles
- [ ] Average 3+ plans per active user
- [ ] Clear feedback for v2 features
- [ ] Decision on monetization model

---

## 12. Post-MVP Roadmap (v2 Ideas)

**Priority 1 (Next iteration):**

- Mobile app or improved mobile web
- Plan export to PDF
- Email verification & password reset
- Plan rating/feedback system

**Priority 2:**

- Google Places API integration
- Map integration
- Share plans via link
- Edit generated plans

**Priority 3:**

- Multi-language support
- Collaboration features
- Booking integrations
- Premium subscription tier

---

## Appendix A: Glossary

- **Wycieczka/Trip:** User's note about planned travel
- **Plan:** AI-generated detailed itinerary
- **Profil podróżnika:** User preferences page
- **MVP:** Minimum Viable Product
- **Rate Limit:** Max number of plans user can generate

---

## Appendix B: Open Questions

1. Landing page content & copy - do we need marketing site or direct to app?
2. Domain name - vibtravels.com available?
3. Beta testing group - who are first 20 users?
4. Legal requirements - need lawyer review for T&C?
5. Support channel - email only or in-app chat?

---

**Document Status:** ✅ Ready for Development  
**Next Steps:**

1. Setup development environment
2. Create Figma wireframes (optional but recommended)
3. Initialize repo & project structure
4. Begin Phase 1 development

---

_Ten dokument jest living document i będzie aktualizowany w miarę postępu projektu i zbierania feedbacku._
