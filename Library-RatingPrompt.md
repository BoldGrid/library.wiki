The RatingPrompt class is designed to manage and display rating prompts.

**What is a rating prompt?**

A rating prompt is an admin notice asking the user to rate a plugin within the wp.org repo.


**General FAQ**

1. Each plugin can add multiple rating prompts, and multiple plugins can add rating prompts.
1. Only one rating prompt will be shown at a time. We do not want 5 different plugins asking for wp.org ratings all at the same time.
1. When a rating prompt for a particular plugin has been dismissed, rating prompts for that plugin will never be shown again.
1. The actual rating prompts are required to be in a config file all by themselves.


**What goes in the config file for a rating prompt?**

Please see BoldGrid Backup's /includes/config/config.rating-prompt.php as an example.