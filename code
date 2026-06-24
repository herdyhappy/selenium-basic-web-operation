from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.chrome.options import Options
import time
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import pandas as pd
import os
import json
import gspread

## CREDENTIALS
credentials = {
  "type": "service_account",
  "project_id": "your-project-id",
  "private_key_id": "your-private-key-id",
  "private_key": "-----BEGIN PRIVATE KEY-----\nYOUR_PRIVATE_KEY\n-----END PRIVATE KEY-----\n",
  "client_email": "your-service-account@your-project.iam.gserviceaccount.com",
  "client_id": "your-client-id",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "your-client-cert-url"
}

## GOOGLE SHEETS SETTINGS
creds = gspread.service_account_from_dict(credentials)
def op(nm,xm):
  sheet = creds.open_by_key(nm).worksheet(xm)
  return sheet

filekey = 'sheet file key'
dashboards = op(filekey,'Sheet1').get_all_records()

## WEB SETTINGS (SELENIUM SETTINGS)
url = "url of the web"
options = Options()
options.add_argument("start-maximized")  # Start maximized
driver = webdriver.Chrome(options=options)
driver.get(url)

## LOGIN

element = None
while element is None:
    try:
        element = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.CSS_SELECTOR, "input[type='email']"))
        )
        print("Logging in...")
    except:
        pass

username = driver.find_element(By.CSS_SELECTOR, "input[type='email']")
username.send_keys('credentials: username / email')
time.sleep(1)

password = driver.find_element(By.CSS_SELECTOR, "input[type='password']")
password.send_keys('password')
time.sleep(1)

submit = driver.find_element(By.CSS_SELECTOR, "button[type='submit']")
submit.click()

element = None
while element is None:
    try:
        element = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.CSS_SELECTOR, "a[href='/master/dashboard']"))
        )
        print("Logged In")
    except:
        pass
## Adding Dashboard

sidebar = driver.find_element(By.CSS_SELECTOR, "a[href='/master/dashboard']")
sidebar.click()
time.sleep(0.5)

for dashboard in dashboards:
    element = None
    while element is None:
        try:
            element = WebDriverWait(driver, 10).until(
                EC.presence_of_element_located((By.XPATH, "//button[text()='Tambah Dashboard']"))
            )
            print(f"Adding Dashboard: {dashboard['code']}, {dashboard['name']}")
        except:
            pass
    
    add = driver.find_element(By.XPATH, "//button[text()='Tambah Dashboard']")
    add.click()
    time.sleep(0.5)
    
    manual = driver.find_element(By.XPATH, "//button[text()='Manual']")
    manual.click()
    time.sleep(0.5)
    
    dash = driver.find_element(By.CSS_SELECTOR, "input[placeholder='Kode unik (contoh: DASH001)']")
    dash.send_keys('Dashboard Code')
    time.sleep(0.5)
    
    type_dash = driver.find_element(By.XPATH, "//span[text()='Pilih platform']")
    type_dash.click()
    time.sleep(0.5)
    
    powerbi = driver.find_element(By.XPATH, "//div[text()='POWER_BI']")
    powerbi.click()
    time.sleep(0.5)
    
    powerbi = driver.find_element(By.XPATH, "//span[text()='Pilih Tipe Dashboard']")
    powerbi.click()
    time.sleep(0.5)
    
    powerbi = driver.find_element(By.XPATH, "//div[text()='AppOwnsData']")
    powerbi.click()
    time.sleep(0.5)
    
    dash = driver.find_element(By.CSS_SELECTOR, "input[placeholder='Nama dashboard']")
    dash.send_keys('Dashboard Name')
    time.sleep(0.5)
    
    inputs = driver.find_elements(
        By.CSS_SELECTOR,
        "input[placeholder='Data Config']"
    )
    
    inputs[0].send_keys("Config 1")
    time.sleep(0.5)
    inputs[1].send_keys("Config 2")
    time.sleep(0.5)
    inputs[2].send_keys("Config 3")
    time.sleep(0.5)
    inputs[3].send_keys("Config 4")
    time.sleep(0.5)
    inputs[4].send_keys("Config 5")
    time.sleep(0.5)
    
    submit_dash = driver.find_element(By.XPATH, "//button[text()='Buat Dashboard']")
    submit_dash.click()
    time.sleep(0.5)
    
    element = None
    while element is None:
        try:
            element = WebDriverWait(driver, 10).until(
                EC.presence_of_element_located((By.XPATH, "//button[text()='OK']"))
            )
            print(f"{dashboard['name']} added!")
        except:
            pass
    
    ok = driver.find_element(By.XPATH, "//button[text()='OK']")
    ok.click()
    time.sleep(0.5)

driver.quit()

print('All processes has been finished')
print('Wiedersehen!')
