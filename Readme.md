# Flutter Quiz App

An interactive mobile quiz application featuring 5 multiple-choice questions with real-time scoring and visual feedback.

## Widgets Used

- **MaterialApp** - Root widget providing Material Design structure and app-wide theming
- **Scaffold** - Basic visual layout with appBar and body structure
- **Column** - Arranges child widgets vertically in a linear stack
- **ListView.builder** - Efficiently creates scrollable list of answer buttons on demand
- **Container** - Box widget for styling with padding, colors, and borders
- **ElevatedButton** - Material Design raised button with tap effects
- **Text** - Displays styled text strings throughout the app
- **LinearProgressIndicator** - Shows quiz progress as a horizontal bar
- **Expanded** - Forces child to fill remaining available space
- **Icon** - Displays Material icons for correct/incorrect feedback

## How to Run
```bash
# Navigate to project
cd quiz_app

# Get dependencies
flutter pub get

# Run on Chrome
flutter run -d chrome
```

For mobile view: Press F12 in Chrome, then Ctrl+Shift+M, and select a phone model.

## Key Attributes Explained here

### 1. children (Column Widget)
Accepts a **List of widgets** arranged vertically. Our quiz uses Column's children to stack the progress bar, question text, answer buttons, and navigation button from top to bottom.
```dart
Column(
  children: [
    LinearProgressIndicator(...),
    Text('Question 1 of 5'),
    Container(...),
    Expanded(child: ListView.builder(...)),
    ElevatedButton(...),
  ],
)
```

### 2. itemBuilder (ListView.builder)
A **callback function** that builds widgets on demand for each list item. Receives context and index, returns a widget. Makes ListView efficient by only building visible items instead of all at once.
```dart
ListView.builder(
  itemCount: 4,  // Number of answers
  itemBuilder: (context, index) {
    return _buildAnswerButton(answers[index], index);
  },
)
```

### 3. setState (State Management)
A **method** that tells Flutter the internal state changed and triggers a UI rebuild. All state variable changes must be wrapped in setState() for the screen to update and reflect those changes.
```dart
void _answerQuestion(int selectedIndex) {
  setState(() {
    _isAnswered = true;
    _selectedAnswerIndex = selectedIndex;
    if (selectedIndex == correctAnswer) _score++;
  });
}
```

## Features

✅ 5 multiple-choice questions  
✅ Real-time score tracking  
✅ Progress indicator  
✅ Color-coded feedback (green = correct, red = wrong)  
✅ Results screen with percentage  
✅ Restart functionality  

## Screenshot

![Quiz App image
<img width="474" height="841" alt="image" src="https://github.com/user-attachments/assets/b253e73f-261a-4081-bcc8-26a9520883da" />
<img width="445" height="849" alt="image" src="https://github.com/user-attachments/assets/20fe406e-4ede-4724-940d-5ac67c2c6417" />

