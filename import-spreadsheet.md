```python
import requests
import csv
import sys
from tqdm import tqdm
from bs4 import BeautifulSoup

s = requests.Session()


def login():
    s.get('https://www.pinguin.place/?pass=password')


def destroy_all():
    r = s.get('https://www.pinguin.place')
    soup = BeautifulSoup(r.content, 'html.parser')

    for item in tqdm(soup.select('.pull-right a.btn')):
        if 'data-method' not in item.attrs:
            continue
        s.delete('https://www.pinguin.place' + item['href'], headers={
            'X-CSRF-Token': get_csrf()
        })


def get_csrf():
    r = s.get('https://www.pinguin.place')
    soup = BeautifulSoup(r.content, 'html.parser')

    return soup.select('meta[name="csrf-token"]')[0]['content']


def add_item(item):
    s.post('https://www.pinguin.place/locations', params={
        'location[name]': item[0],
        'location[address]': item[1],
        'location[phone_number]': item[2],
        'location[notes]': item[11],
        'location[link]': item[3],
        'location[verified]': '1',
        'hours[Sunday]': item[4],
        'hours[Monday]': item[5],
        'hours[Tuesday]': item[6],
        'hours[Wednesday]': item[7],
        'hours[Thursday]': item[8],
        'hours[Friday]': item[9],
        'hours[Saturday]': item[10],
        'authenticity_token': get_csrf()
    })


def load_items():
    with open(sys.argv[1], 'rb') as f:
        r = csv.reader(f)

        for row in r:
            if row[0] == 'Name' or row[0] == 'Link to form':
                continue

            yield row

login()
destroy_all()
for row in tqdm(load_items()):
    add_item(row)
```