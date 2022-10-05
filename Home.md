Welcome to the space whether form wiki!
# Form and Ionex plot

1. create design for the form in Qt designer.
![image](https://user-images.githubusercontent.com/97363752/194017018-f033285e-2d67-4710-a266-1dcf8a81590d.png)
2. change the designer auto generated code to python script using pyuic5
3. install libraries :- PyQt5 , Matplotlib, cartopy, BeautifulSoup.
4. to work with cartopy the installation is a bit different. install it with conda package manager. there are guide lines in there website. https://scitools.org.uk/cartopy/docs/latest/installing.html follow the link.
5. to extract downloaded file I used patool which it also have dependencies like gzip or 7z.
6. after TEC ionex data extracted put it into arrays and plot the data. as the the time changes in hourly manner the plot also changes in the form.
![image](https://user-images.githubusercontent.com/97363752/194020140-23201dca-757b-4f9c-a273-bd18a42d5b3b.png)

# Web Scraping and dst plot
1. Beutyfulsoup is used to scrape https://wdc.kugi.kyoto-u.ac.jp/dst_realtime/presentmonth/.
2. and save the data to kyotob.csv file.
![image](https://user-images.githubusercontent.com/97363752/194021072-5ddacf5c-5c19-4e30-9be4-72686d73bcec.png)
3. reading the data with pandas to change it to data frame.
4. after it is changed into the data frame we use  matplotlib to plot the data frame
5. after that display the real time  data hourly from kyoto dst

# Image Links and YouTube video link
1.inserting the links to pyqt labels 
![image](https://user-images.githubusercontent.com/97363752/194026057-0fce4827-8f21-438a-aeed-f2921ca51e43.png)

2. it  will update and send request at a certain time to the website  and it use pyqt web class
![image](https://user-images.githubusercontent.com/97363752/194028011-9b1cd033-e44e-420e-be0c-22a9d35ef0c3.png)
![image](https://user-images.githubusercontent.com/97363752/194028387-0f286cd7-a883-4efe-a5bc-0dbdeedd20b8.png)

 
 