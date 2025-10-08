# 504-Flask-Assignment2

# Flask on Cloud VM (Assignment 2)

## Student Info
- Name:  Xiao Hong Chen
- Cloud Provider:  Google Cloud

## Video recording: 
- Zoom/Loom: 
    - [Flask Creation](https://www.loom.com/share/5bd259340def45fcaa1817c98d77d9ac?sid=a0f3ae29-e9b1-46c1-9d4f-1c61e9074209)
    - [Flask Deletion](https://www.loom.com/share/95bee3a52a57453aac1f537fe895d353?sid=1dc0fc2e-532a-42b6-ae41-4100c855ab5b)


## Steps
### 1. VM Creation
![creating VM instance](Images/1pic.png)
![changing disk](Images/2pic.png)


### 2. Networking (Port 5003 Open)
![allowing HTTP](Images/3pic.png)
![enabling TCP Port 5003](Images/4pic.png)
![allowing all instances and put IP4 source range](Images/5pic.png)
allow all source instances and put IP4 source range as 0.0.0.0/0 to allow all ranges


### 3. OS Update + Python Install
![update OS](Images/6pic.png)
- update OS
    ``` 
    sudo apt update && sudo apt upgrade -y
    ```
![install git and others](Images/7pic.png)
- install git, python3 and pip:
    ```
    sudo apt install git python3 python3-pip python3.13-venv -y
    ```

### 4. Flask App Running
![terminal](Images/9pic.png)
- copy flask template and cd into folder
```
git clone https://github.com/hantswilliams/HHA-504-2025-FlaskStarter.git
cd HHA-504-2025-FlaskStarter
```
- create new virtual environment and activate said virtual environment
```
python3 -m venv venv
source venv/bin/activate
```
- install pip requirements
```
pip install -r requirements.txt
```
- run app on port 5003
```
python3 app.py
```
![flask running](Images/8pic.png)

### 5. Public IP Access
URL: http://34.172.225.209:5003  
![domain running](Images/12pic.png)


### 6. (Bonus) Domain Name
Domain: http://chickenteriyakipapi.me:5003  
After creating a free domian with namecheap with GitHub Student, go onto namecheap and click manage, advanced DNS, add new record and put in the IP address given with one host being "@" and another being "www"
![add domain a into namecheap](Images/11pic.png)


after a few minutes, your domian should work
![chickenteriyakipapi](Images/10pic.png)
