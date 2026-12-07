# TOKILIFE – ADDITIONAL MASTER DEVELOPMENT REQUIREMENTS

**Version 2.0 – Enhanced AI, Custom Categories & iPhone Notifications**

These requirements are mandatory additions to the original TokiLife Master Development Prompt. Preserve all existing requirements and integrate these features into the appropriate development phases.

---

## 38. Enhanced English AI Example Inputs

Expand the AI Assistant with realistic English natural-language examples. Users must be able to type or speak naturally without following a fixed command format.

### 38.1 Reminder examples

The AI must understand examples such as:

1. “Remind me tomorrow at 9 AM to call my mother.”
2. “I have a meeting with John next Monday at 2 PM. Remind me 30 minutes before.”
3. “My electricity bill is due on the 15th of every month.”
4. “Remind me to pay my internet bill three days before the due date.”
5. “My best friend's birthday is on December 20. Remind me one week before.”
6. “Schedule a dentist appointment for January 15 at 11 AM.”
7. “Remind me every Friday at 5 PM to submit my weekly report.”
8. “I have a flight on March 10 at 7 AM. Remind me the previous evening.”
9. “Remind me to renew my passport two months before it expires.”
10. “Create a high-priority reminder to submit my project before Friday.”
11. “Remind me to take my documents when I leave for the airport.”
12. “I need to follow up with my client three days after our meeting.”
13. “Create a daily reminder to study English at 8 PM.”
14. “Remind me about my wedding anniversary every year.”
15. “I need to complete my assignment by tomorrow evening.”

### 38.2 Advanced natural language examples

The AI must also understand:

- “What do I have scheduled for tomorrow?”
- “Show me all my overdue reminders.”
- “What important events are coming up this month?”
- “Create a reminder for my next salary payment.”
- “Help me organize my tasks for today.”
- “Find all meetings scheduled for next week.”
- “Which bills are still pending?”
- “Create a preparation checklist for my upcoming trip.”
- “Summarize my meetings for this week.”
- “Move my meeting to the following day at the same time.”

### 38.3 AI processing requirements

For every natural-language request, the AI must:

1. Identify the user's intended action.
2. Extract relevant dates and times.
3. Detect the appropriate category.
4. Identify priority.
5. Extract recurrence information.
6. Identify requested notification schedules.
7. Detect missing or ambiguous information.
8. Present a structured confirmation preview.
9. Allow the user to edit the extracted information.
10. Save only after explicit user confirmation.

Never assume an unspecified year, time, date, or time zone when it could change the intended event. Support English, Urdu, Roman Urdu, and multilingual input.

---

## 39. Custom Reminder Category Creation

Upgrade the Smart Reminder Categories module. Users must be able to create their own categories instead of being restricted to predefined categories.

### 39.1 Custom category features

Users can:

- Create a category and enter a custom category name.
- Select an icon from Lucide Icons and choose a category colour.
- Add an optional description.
- Create subcategories.
- Edit existing custom categories, including changing icons and colours or renaming them.
- Delete custom categories.
- View reminders belonging to each category.

### 39.2 Suggested custom categories

These are suggestions, not mandatory fixed categories:

- Gym & Fitness
- Work Projects
- Personal Goals
- Shopping List
- Vehicle Maintenance
- House Maintenance
- Pet Care
- Legal Documents
- Investments Tracking
- Religious Events
- Social Activities
- Job Applications
- Online Courses
- Subscription Renewals

### 39.3 Category management interface

Create a dedicated category management screen with:

- Predefined Categories and My Custom Categories sections.
- A prominent Create New Category button.
- Category search.
- Category icons and colour indicators.
- Number of reminders per category.
- Edit and delete actions.

### 39.4 Category validation and deletion safety

- Category names are required.
- Prevent duplicate category names for the same user.
- Validate category colours and limit category name length.
- Prevent accidental deletion when reminders are linked.
- Before deleting a category, ask whether to reassign its reminders to another category or remove the category association.
- Never delete associated reminders automatically.

### 39.5 AI category integration

The AI Assistant must recognize user-created categories and suggest the user's existing matching category. For example, if the user created “Vehicle Maintenance,” the request “Remind me to change my car engine oil next Saturday” should suggest that category. Always allow manual category selection before saving.

### 39.6 Database updates

Extend the categories table with:

- `description`
- `parent_category_id`
- `updated_at`

Enforce user ownership and appropriate uniqueness constraints. Predefined categories must remain available, and custom categories must be associated with their respective user accounts.

---

## 40. Advanced iPhone Notification Sound System

This is a high-priority requirement. TokiLife must provide audible reminder notifications on iPhones, not just silent notification banners.

### 40.1 Primary requirement

When a reminder reaches its scheduled notification time, the user's iPhone should receive a notification with an audible alert sound whenever supported by the installed application, device settings, and notification permissions.

The notification should work when the TokiLife interface is open, the application is running in the background, the phone is locked, the user is using another application, and the application is closed—subject to the supported notification architecture and operating system behaviour.

### 40.2 Native iOS notification integration

Do not rely exclusively on browser JavaScript audio or Web Push for native iPhone notification sounds. Use Capacitor as the preferred Android and iOS packaging solution.

Implement native iOS notification integration using:

- Apple UserNotifications framework.
- `UNUserNotificationCenter`.
- `UNNotificationRequest`.
- `UNNotificationContent`.
- `UNNotificationSound`.
- APNs for remote push notifications.
- Capacitor Local Notifications plugin or an appropriate native integration.

### 40.3 Notification sound options

Provide sound preferences in User Settings:

1. Default iPhone Notification Sound.
2. TokiLife Custom Reminder Sound.
3. Short Reminder Alert.
4. Gentle Reminder Alert.
5. Urgent Reminder Alert.
6. Silent Notifications.

Allow users to enable or disable notification sounds. Use the default system notification sound as the reliable initial option for native iOS notifications. If custom sounds are implemented, include the required audio assets in the native application bundle and follow Apple's supported audio format and duration requirements. Do not attempt to reproduce Apple's proprietary notification sounds.

### 40.4 Reminder notification behaviour

When a reminder becomes due:

1. The backend scheduler identifies the due notification.
2. The notification delivery system processes the job.
3. The user's registered device receives the notification.
4. iOS displays the notification.
5. iOS plays the configured notification sound when permitted.
6. The notification appears in Notification Center.
7. The user can tap the notification to open the corresponding reminder.

Include notification actions where supported: Open Reminder, Mark Complete, Snooze, and Dismiss.

### 40.5 Important notification settings

Add these settings:

- Enable Push Notifications.
- Enable Reminder Sounds.
- Select Notification Sound.
- Enable Urgent Reminder Alerts.
- Enable Birthday Alerts.
- Enable Payment Alerts.
- Enable Meeting Alerts.
- Enable Sound for Recurring Reminders.
- Notification Preview Preferences.

### 40.6 iPhone and iOS platform limitations

Implement separate notification strategies:

- **iOS Native Application (Capacitor):** Use native iOS local notifications for locally scheduled reminders and APNs for remote notifications. Configure notification sound through the native notification content.
- **iOS PWA:** Support Web Push for eligible Home Screen web apps on supported iOS versions. Clearly document that PWA Web Push does not provide the same custom notification sound control as native iOS notifications.
- **Android:** Use supported Android notification channels and notification sound settings.
- **Desktop browsers:** Use Web Push and the browser/operating system notification system.

Never claim guaranteed audible notification delivery. Respect device silent mode, Focus and Do Not Disturb, notification permissions, per-app sound settings, operating system restrictions, network availability, and battery/background execution policies. Do not bypass Apple's notification restrictions.

### 40.7 Critical and urgent reminders

Urgent reminders must receive an appropriate high-priority notification delivery configuration where supported. Do not use Apple's Critical Alerts entitlement unless it has been separately approved by Apple. Do not promise that ordinary reminders can bypass Silent Mode or Focus settings.

### 40.8 Notification testing

Test on actual iPhone hardware. Verify:

1. Notification permission request.
2. Default notification sound.
3. Custom notification sound, if implemented.
4. Notification when application is open.
5. Notification when application is in the background.
6. Notification when the screen is locked.
7. Notification after application termination.
8. Snooze behaviour.
9. Notification actions.
10. Duplicate notification prevention.
11. Recurring reminder notifications.
12. Notification settings changes.
13. Silent mode and Focus behaviour.
14. APNs delivery.
15. PWA notification limitations.

Do not mark iPhone notification sound integration complete based only on browser simulation.

---

## 41. Updated User Experience Requirements

Integrate the new features throughout TokiLife.

### Reminder creation screen

Add a category selector, Create Custom Category shortcut, custom category icon and colour, notification sound preference, and multiple notification schedules.

### Settings screen

Add a dedicated Notification Sound Settings section.

### AI Assistant

Add an expanded English example gallery. Include example prompts that users can tap to insert into the AI input field.

### Category management

Provide a complete category management interface.

### Mobile experience

Ensure all new features work on mobile screens starting at 375px width. Use accessible controls, clear labels, and touch-friendly interactions.

---

## 42. Updated Development Phases

Integrate these requirements into the existing seven phases.

### Phase 1 – Foundation

- Preserve official branding.
- Add custom category management UI foundations.
- Add notification settings UI foundations.

### Phase 2 – Authentication and Accounts

- Preserve secure user-specific category ownership.
- Implement appropriate category permissions.

### Phase 3 – Core Reminder Engine

- Implement custom category CRUD.
- Implement user-created subcategories.
- Integrate AI category detection with custom categories.

### Phase 4 – Notification System

- Implement native iOS notification architecture.
- Integrate Capacitor Local Notifications.
- Integrate APNs.
- Implement configurable notification sounds.
- Maintain existing Web Push functionality.
- Test actual iPhone notification behaviour.

### Phase 5 – AI Integration

- Add expanded English examples.
- Improve multilingual natural-language processing.
- Recognize custom categories.
- Preserve explicit confirmation before saving.

### Phase 6 – Advanced Features

- Integrate category filters with search and analytics.
- Integrate notification sound preferences with user settings.

### Phase 7 – Polish and Deployment

- Test custom categories.
- Test iPhone notifications on physical devices.
- Verify Android notification behaviour.
- Document native iOS and Android packaging.
- Verify PWA and native application differences.

---

## 43. Final Acceptance Criteria

The updated TokiLife application must pass these additional tests:

1. AI understands the English example commands.
2. AI extracts dates and times correctly.
3. AI asks for clarification when necessary.
4. AI does not save without confirmation.
5. Users can create custom categories.
6. Users can edit custom categories.
7. Users can delete custom categories safely.
8. Users can assign custom icons and colours.
9. Users can create subcategories.
10. AI recognizes existing custom categories.
11. Users can configure notification sounds.
12. Native iPhone notifications use the configured supported sound.
13. Notifications work with the screen locked when supported.
14. Notification actions work correctly.
15. Android notification sounds work.
16. PWA limitations are documented.
17. No notification feature falsely reports successful delivery.
18. All user-specific categories and notifications remain private.

**Final priority:** TokiLife must deliver an intelligent, customizable reminder experience with reliable notification infrastructure. Every user should be able to organize life using their own categories, communicate naturally with the AI Assistant, and receive audible reminder alerts on supported devices.

> Remember Every Moment. Manage Every Day.
