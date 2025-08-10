
# Personal Expense Tracker (Flutter)

A simple, polished Flutter app to track personal expenses — perfect for an internship project.
Features:
- Add / edit / delete expenses
- Filter by month
- Monthly total and simple visual summary
- Data saved locally using `shared_preferences`
- Provider for state management
- Easy to extend (charts, Firebase, PDF export)

## How to use
1. Install Flutter SDK.
2. Create a new Flutter project or replace the `lib/` and `pubspec.yaml` with files from this repo.
3. Run `flutter pub get`
4. Run the app with `flutter run`

## Files included
- `lib/main.dart` — app entry point
- `lib/models/expense.dart` — expense model
- `lib/providers/expense_provider.dart` — provider to manage saved expenses
- `lib/screens/home_screen.dart` — main UI
- `lib/screens/add_expense_screen.dart` — add/edit screen
- `lib/widgets/expense_tile.dart` — expense list item widget
- `pubspec.yaml` — dependencies
- `.gitignore`

## Next polish ideas
- Add Firebase Auth + Firestore sync
- Add charts using `fl_chart`
- Export PDF or CSV file (save to device)
- Add animations and nicer UI (dark mode, themes)

