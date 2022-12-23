# Coincoin

# Bouchot
## Installing
### Prerequisites
- PHP 7+
### Tutorial
1. Download and extract the Github repo
2. Open a terminal in the "src" folder
3. Run `php -S localhost:<choose a port>`
4. Go to `localhost:<the port you chose>/coincoin.html` to verify that all is working well
## Custom word ban list
1. Open config.php in a text editor
2. Add words to the PHP array named `$threebune_banlist`
   - Optionally, change what the word is replaced by with `$threebune_replacement`.