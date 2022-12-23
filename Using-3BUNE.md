# Coincoin
## Individual components
![image](https://user-images.githubusercontent.com/74744603/209388327-4911e130-2f21-4c6a-9187-249aa93043ba.png)
### User-Agent
![image](https://user-images.githubusercontent.com/74744603/209388468-27b53668-b1e1-43f8-95d6-a675b707bd20.png)

This acts as a username. To save your username, use the "Save User-Agent" button.
### Save User-Agent button
![image](https://user-images.githubusercontent.com/74744603/209388612-8111b32b-12a0-4c95-a337-3470261bc1cb.png)

Click it once to save your username to your cookies. The username will automatically be applied on the next session.
### Manual Refresh button
![image](https://user-images.githubusercontent.com/74744603/209389310-532c3adb-1f9a-40fe-adcf-f64fbe15e6f3.png)

Click it once to manually refresh the chat box.

### Refresh rate
![image](https://user-images.githubusercontent.com/74744603/209391109-b55935a8-a0ec-421e-8fc7-86756d7b0dcd.png)

This is the number of milliseconds before the chat box automatically refreshes. To change it, write a new number and press on Enter.
### Totoz Manager
![image](https://user-images.githubusercontent.com/74744603/209391399-562792bc-66a7-432d-9376-f496abcc9239.png)

**Search box and search button:**

![image](https://user-images.githubusercontent.com/74744603/209391439-3808b027-5da9-4990-a1a2-29b9136e1b92.png)

Enter your search term in the input box and click on "Search". The results will appear in the results box.

**Results box:**

![image](https://user-images.githubusercontent.com/74744603/209391804-e8c1dfce-36b4-4dc2-b980-13dce56b0a1d.png)

This shows all the available totoz for a given search term. To use the totoz, click on its image.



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