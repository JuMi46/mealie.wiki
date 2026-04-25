# 1. Recipe Instruction Timers Refactored as an Object
* Timer data on recipe steps was previously a number; it is now a structured RecipeTimer object with dedicated database model, schema, and migration (with fields id, duration, text, timers_active).
* Frontend timer input (TimerInput.vue) and the timer edit component (RecipeEditTimers.vue) were updated accordingly.
* Scrapers were updated to correctly populate the new timer structure when importing recipes.
<img width="642" height="263" alt="image" src="https://github.com/user-attachments/assets/e2e00c39-ee1b-4371-8a40-395b5271abb1" />

# 2. Active Timers Saved to Database
* When a user starts a timer while cooking, it is now persisted to the database as a RecipeTimerActive record (with fields like recipe_id, instruction_id, timer_id, start_time, duration).
* A dedicated /timers REST API with full CRUD was added (mealie/routes/timers/__init__.py).
* A scheduled daily cleanup task (delete_old_timers_active) automatically removes expired timer records.
# 3. Real-Time Timer Sync Across Devices and Users via WebSocket
A WebSocket endpoint (/timers/ws/active) was added so that all devices connected to the same household see live timer updates in real time.
When a timer is started, updated, or stopped on one device, all other open sessions in the household receive the change immediately.
JWT-based authentication (including long-lived tokens and cookie tokens) is supported for WebSocket connections.

# 4. User Settings: Show All Household Timers
Two new per-user preference settings were added (accessible from the user profile edit page):
* show_all_household_timers_in_recipe – Show active timers started by other household members inside the same recipe view.
* show_all_household_timers – Show all household members' active timers in a global/overview/other recipes view.

# 5. New "Timer" Webhook Type
* A new WebhookType.timer was added alongside the existing mealplan webhook type.
* Timer webhooks support three event triggers: started, updated, and stopped.
* Extra fields for timer webhooks: timer_event, is_deep_link (send a deep-link URL instead of a standard payload), and an optional user_id to scope the webhook to a specific user.
* A dedicated Timer Webhooks edit page (/household/webhooks/timer) was added in the frontend, separate from the meal-plan webhooks page (/household/webhooks/mealplan).
* Webhook payload includes **action** (create/update/delete), **timerId**, **length**, **completeTime**, **completeTimeInMs**, **message**, **recipeLink**.
* Option to send webhook as an intent via deep link.
<img width="625" height="900" alt="image" src="https://github.com/user-attachments/assets/260ef33d-9ed2-450c-b006-617adbe96656" />

# 6. Updated Recipe page to better support links from webhook target
* If user starts a timer while in Cook mode, the RecipeLink sent via webhook reflects that and opens recipe in Cook mode.
* TimerId is sent via webhook so when opening the link, the recipe page scrolls to show that timer in view.

# 7. Automatic "Stop Timer" Webhook Before Alarm
When a timer has 3 seconds remaining and the screen/tab is active, the frontend proactively fires a stopped timer webhook. This allows an external automation (e.g. Home Assistant) to silence a connected alarm at other locations before it rings.

# 8. Stable recipe_instruction Row Identity
Recipe instructions now preserve their database row IDs across saves (instead of being deleted and re-inserted). This ensures timer IDs embedded in webhook payloads remain valid even after the recipe is saved.