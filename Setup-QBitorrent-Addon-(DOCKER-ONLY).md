## 1. Create a new category in qBitorrent:
![Screenshot 2024-01-10 at 11 48 34 AM](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/67c6580d-b7e1-4ff6-abdb-371773f599e8)

![Screenshot 2024-01-10 at 11 49 31 AM](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/2cc9310e-7524-4e70-9e64-4a51ed9863fa)

## 2. Set "Assign Category" in your RSS feed to the newly-created category and set the "Add Paused" option to "Always".
![Screenshot 2024-01-10 at 12 09 05 PM](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/78f002d2-4f96-4cf6-8b3d-40b47d821473)

## 3. Set ```uncheck_non_qbit_upgrades_toggle = True``` at the top of settings.py
![Screenshot 2024-01-10 at 12 16 49 PM](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/ff99473b-ab06-4551-9cd5-f0f58bba1117)

## 4. Fill out your connection details at the bottom of settings.py:
![Screenshot 2024-01-10 at 11 57 12 AM](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/4221210b-4e02-4897-acac-01917ceafacc)

## (OPTIONAL) 5. Set ```delete_unacceptable_torrent_titles_in_qbit = True``` if you want it to purge torrents whose titles contain an unacceptable keyword.
![image](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/866cc8f6-6840-40b1-90a3-5f236f4a0a74)

## REMINDER 1. Don't forget to override settings.py in your docker config, otherwise it won't use your custom settings.py file!
### Docker Compose
![image](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/ac709ffa-c92e-4ace-94c8-9f45cbf4ca76)
### Docker Create
![image](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/9326882b-1a80-4895-a6aa-158909655fef)

## REMINDER 2. Don't forget to redirect the "logs" location in your docker config, otherwise the logs won't be kept outside the container!
### Docker Compose
![image](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/065eba1c-7062-4963-97d5-53f1f64ba80d)
### Docker Create
![image](https://github.com/zachstultz/komga-cover-extractor/assets/8385256/b8816202-fd8e-4f32-a759-dc39bb014661)



