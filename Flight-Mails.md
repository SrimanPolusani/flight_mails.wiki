# Description
The program takes the user's name and email as inputs, storing this information in a Google Sheet. Simultaneously, flight requirements like the desired destination and prices are stored in another Google Sheet. To interact with these sheets, the program uses Google APIs and the gspread module for reading and writing operations.

Essential data about desired destinations is gathered through an Tequila API. This data is then cleaned and converted into a message containing details such as the total cost, duration, and flight exchanges. Finally, this message is emailed to all users listed in the spreadsheet.

# Tools Used
* Modules: Requests, Smtplib and Gspread
* APIs: Tequila and Google APIs
* Programming Language: Python 3

# Code
1. main.py
```Python
# <-------IMPORT STATEMENTS------->
from datetime import datetime as dt
from datetime import timedelta as time_change
import requests
from write_read_gsheets import ReadWrite
from email_sender import MailMan
from user_reg import RegisterUser
from passcode import API_KEY

# <-------CONSTANTS------->
TRAVEL_API_ENDPOINT = "https://tequila-api.kiwi.com/v2/search"

# <-------Instance of Read_Write Object------->
editor = ReadWrite()
cities_low_cost = editor.city_low_cost_dict
input_bot = RegisterUser()


def opening_lines():
    print(input_bot.welcome, end="\n")
    print(input_bot.proclaimation, end="\n")


class FlightTrackerBot:
    def __init__(self):
        today = dt.now()
        after_10_days = today + (time_change(days=15))
        formated_today_date = today.date().strftime("%d/%m/%Y")
        formated_after_10days = after_10_days.date().strftime("%d/%m/%Y")

        self.travel_parameters = {
            "fly_from": "LON",
            "fly_to": "",
            "dateFrom": "{}".format(formated_today_date),
            "dateTo": "{}".format(formated_after_10days),
        }

        self.travel_header = {
            "Content-Type": "application/json",
            "apikey": API_KEY
        }
        self.general_message = 'Current Lowest Prizes\n\n'

        self.cheap_flight_message = ""

    def input_process(self):
        user_input = input_bot.take_input()
        editor.upload_user_info(user_input)
        not_end_reg = input("\nAre there any other users? Yes(y) or No(n): ")
        if not_end_reg == "y":
            self.input_process()
        else:
            pass

    def create_via_message(self, a: int, via_cities: list):  # sentence creator
        end_message = ''
        if len(via_cities) > 3:
            while a <= len(via_cities) - 1 - 1 - 2:
                end_message += f"{via_cities[a]}, {self.create_via_message(a + 1, via_cities)}"
                return end_message
            end_message += "{} and {}.".format(via_cities[-3], via_cities[-2])
            return end_message

        elif len(via_cities) == 3:
            end_message = f"{via_cities[0]} and {via_cities[1]}."
            return end_message
        elif len(via_cities) == 2:
            end_message = f"{via_cities[0]}."
            return end_message
        else:
            end_message = ""
            return end_message

    def check_prizes(self, exchange_rate: int, currency: str):
        self.cheap_flight_message = ''

        for city, our_low_cost in cities_low_cost.items():
            self.travel_parameters["fly_to"] = city
            response = requests.get(url=TRAVEL_API_ENDPOINT, params=self.travel_parameters, headers=self.travel_header)
            response.raise_for_status()
            data = response.json()  # Want to see API json data? Print this.
            print(data)
            try:
                data_low_price = int(
                    data['data'][0]['price'] * exchange_rate)
            except IndexError:
                continue
            flight_route = [route_dict['cityTo'] for route_dict in data['data'][0]['route']]
            print(f"{city} route is {flight_route}")

            if not len(flight_route) <= 1:
                via_end_message = f"via {self.create_via_message(0, via_cities=flight_route)}"
                print(via_end_message)
            else:
                via_end_message = ''

            l_departure_date = data['data'][0]['local_departure'][:10]
            date_time_sentence = "Local date of departure: {}\n".format(l_departure_date)

            l_departure_time = data['data'][0]['local_departure'][11:16]
            date_time_sentence += "Time of departure: {}".format(l_departure_time)
            print(date_time_sentence)

            flight_duration = "{:.2f}".format((data['data'][0]['duration']['total'] / 60) / 60)
            duration_sentence = "Flight duration: {} hrs\n\n".format(flight_duration)
            print(duration_sentence)

            if (int(our_low_cost) * exchange_rate) >= data_low_price:
                self.cheap_flight_message += "{} flight is lowest ever! cost: {} {}\nRoute: From London to {} {}\n{}\n{}".format(
                    editor.find_city_name(city).upper(),
                    data_low_price,
                    currency,
                    editor.find_city_name(city).title(),
                    via_end_message,
                    date_time_sentence,
                    duration_sentence
                )
            else:
                self.general_message += "London to {} at {} {}\nRoute: From London to {} {}\n{}\n{}".format(
                    str(editor.find_city_name(city)).title(),
                    data_low_price,
                    currency,
                    editor.find_city_name(city),
                    via_end_message,
                    date_time_sentence,
                    duration_sentence
                )

    def email_initiator(self):
        email_sender = MailMan()

        if len(self.cheap_flight_message) == 0:
            email_sender.send_email(sending_message=f"Subject:Cheap Flight Rates\n\n{self.general_message}",
                                    to_email_list=editor.emails_list())
        elif len(self.cheap_flight_message) != 0:
            email_sender.send_email(
                sending_message=f"Subject:Found an All Time Cheap Flight Offer\n\n{self.cheap_flight_message}\nAlso check these\n"
                                f"{self.general_message}", to_email_list=editor.emails_list()
            )


# <-------Instance of FlightTrackerBot Object------->
flight_bot = FlightTrackerBot()
opening_lines()
flight_bot.input_process()

flight_bot.check_prizes(exchange_rate=1, currency="EUROS")
flight_bot.email_initiator()
```
2. email_sender.py
```Python
from smtplib import *
import ssl


# <-------It sends emails------->
class MailMan:
    def __init__(self):
        self.cdc = ssl.create_default_context()
        self.sender_email = "fakepsyche@gmail.com"
        self.app_password = "wldd cakd wvke pmsf"

    def send_email(self, sending_message, to_email_list: list):
        with SMTP_SSL("smtp.gmail.com", port=465, context=self.cdc) as server:
            server.login(self.sender_email, self.app_password)
            for to_email in to_email_list:
                server.sendmail(self.sender_email, to_email, msg=sending_message)
```
3. user_reg.py
```Python
# <-------It registers users------->
class RegisterUser:
    def __init__(self):
        self.first_name = ""
        self.last_name = ""
        self.email = ""
        self.welcome = "Welcome to Angela Yu Flight Club"
        self.proclaimation = "We will check the best flight deals for you"

    def take_input(self):
        self.first_name = input("\nEnter your first name: ").title()
        self.last_name = input("Enter your last name: ").title()
        self.email = input("Enter your email: ")
        return self.first_name, self.last_name, self.email
```
4. write_read_gsheets.py
```Python
import gspread

from oauth2client.service_account import ServiceAccountCredentials

dic = {}
cities_list = []
cost_list = []
SCOPE = [
    'https://www.googleapis.com/auth/spreadsheets',
    'https://www.googleapis.com/auth/drive'
]
user_email_list = []

CREDS = ServiceAccountCredentials.from_json_keyfile_name("./flight_keys.json", scopes=SCOPE)


# <-------It reads and writes google sheets------->
class ReadWrite:
    def __init__(self):
        self.file = gspread.authorize(CREDS)
        self.workbook = self.file.open("cheapFlights")
        self.flight_sheet = self.workbook.sheet1
        try:
            self.user_sheet = self.workbook.add_worksheet("Sheet2", 100,
                                                          1000)  # create a new one if there is not sheet2
        except gspread.exceptions.APIError:
            self.user_sheet = self.workbook.get_worksheet(1)  # index starts for 0. So it's 1 for sheet2
        self.city_low_cost_dict = self.create_city_dict()

    def create_city_dict(self):  # Creates a dict with info in sheet1. IACA CODE: Desired cheap prize
        a = 1
        for city in self.flight_sheet.range("B2:B11"):
            a += 1
            dic[city.value] = self.flight_sheet.acell(f"C{a}").value
        return dic

    def find_city_name(self, iaca_code: str):  # Takes IACA CODE as input and gives city name as output
        b = 1
        for city in self.flight_sheet.range("B2:B10"):
            b += 1
            if iaca_code == city.value:
                city_name = (self.flight_sheet.acell("A{}".format(b))).value
                return city_name

    def upload_user_info(self, info_tuple):  # Uploads the provided user info to sheet2
        lst = [info for info in info_tuple]
        self.user_sheet.append_row(lst)

    def emails_list(self):  # Takes emails from column 2 (B) and makes a list
        for index, email in enumerate(self.user_sheet.col_values(3)):
            if index == 0:
                pass
            else:
                user_email_list.append(email)
        return user_email_list
```
