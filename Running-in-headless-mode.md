import os


from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.common.by import By
from webdriver_manager.chrome import ChromeDriverManager

opt=Options()
opt.add_argument("--headless")

driver = webdriver.Chrome(ChromeDriverManager().install(),chrome_options=opt)
driver.get("http://www.google.com")
driver.find_element(By.NAME,"q").send_keys("India")
driver.get_screenshot_as_file(os.getcwd()+"/screenshots" + "Selenium_" + "Alilang"+".png")



