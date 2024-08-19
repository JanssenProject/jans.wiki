## Data preparation

1. Install Jans CE into VM with all required components. During install select LDAP server. It's most easier way to copy data developer workstation
2. Copy folders to local disk to tree like this:

```
  D:\Developement\jans\jans_1.1.3-2024-07-08
   |-etc
     |- certs\*
     |- jans\*
   |-jans-setup
   |-jython-2.7.3
   |-opendj
```

## Eclipse plugins

Install next Eclipse plugins:

* Apache Directory Studio (select browser part only)
* Eclipse jetty 7.0.0

## Run server locally

This section shows how to run Fido2 server, for example

1. Start OpenDJ from local folder.
2. Connect to OpenDJ with Apache DS plugin and update config
![изображение](https://github.com/user-attachments/assets/66237539-0521-49cd-b1b4-14c868243921)


3. Configure new Jetty Webapp run configuration. Here are screenshots:
![изображение](https://github.com/user-attachments/assets/b98c31db-45b9-424f-b8c4-8a2f50b649dd)
![изображение](https://github.com/user-attachments/assets/331365b5-c6ca-47ee-bed5-53b51b532842)
![изображение](https://github.com/user-attachments/assets/bb8b7e92-0257-4977-8afd-316e7a788f1f)
![изображение](https://github.com/user-attachments/assets/11d01590-3c14-42fc-83fa-f8c0d460997d)
![изображение](https://github.com/user-attachments/assets/bba3e16f-04d5-44f1-bbd8-76f6dc4366d3)
![изображение](https://github.com/user-attachments/assets/198e57b3-3888-4199-82ab-64a507abc9eb)
![изображение](https://github.com/user-attachments/assets/b29d3482-3550-422f-999e-b949e84dc13e)


## Expected result
![изображение](https://github.com/user-attachments/assets/fa86fa36-732a-438f-9967-6033409c8832)

![изображение](https://github.com/user-attachments/assets/5eedc7da-c71e-47fb-80e8-540f61321bff)

 

