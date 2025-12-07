購買網址
https://detail.tmall.com/item.htm?_u=q9omv2u5e58&id=620545735744&pisk=gu9gTENZmC56qS2_smXssDpsYpld5O6X3EeAktQqTw7Ic5FtfsS2mEvv6n7AnEYDoNCq5OpD-3txfKn1Qxj2yeXvXNQv-mY9c-3sGOe4oFtr5hQxfKbV-F8cGc_AuZYv0CnKeYK6ft6Vo4H-ern04uYggGyZ0MSf0DIZACk2at6qyqVL31MlhFA4W2r4TM7CmR7V_EyeYibF0ZPwuw5F4gUN3t8qx6ScbizV35rU8ibUgiWVbMyF4iNa7Z7qxH7C0t72u1oHYwsV3ZlAi-7k3p9El4TSjAK2GpjGsa-nO-yc98CNzN_U3f9hj4_ybw243NFeIStHXV2WvO92rgLtLRYk03OVtK4ErZ9HYdR2APmFEHApw1An7-bpBifP36q43HxNJUvVUYzhAB-9gdTgm-S6BLCcP6m4hsBee_RySoiWYOS2l_9xPR_w039WwTDgPGAeq9jrcWPPbJ2fYmpUGS1NAMbJUH96NT0egPnnx7G1_MstyDm3GS1NAMb-xDV751SCX4C..&spm=a1z09.2.0.0.6a412e8dYvwnNp
要選可以網管的型號
![alt](https://github.com/maxrdnewmoney/hapoe108d/blob/main/1764578193554.jpg)
如沒拿到內網IP
預設ip為:10.0.0.10
登人後修改IP,先將dhcp關閉,在改內網固定IP
將 poe108d_scraper.py 放入 /homeassistant/scripts/poe108d_scraper.py
修改switch 密碼
進入 terminal chmod a+x /config/scripts/poe108d_scraper.py
將 poe108d_sw.yaml 放入 /homeassistant/packages/poe108d_sw.yaml
修改switch 作用的switch ip
將 shell_command.yaml 放入 /homeassistant/packages/poe108d_sw.yaml

自動化
`重起 switch `
`action: shell_command.poe108d_switch_reboot`
`data: `
  `ip: 192.168.60.15`
重起port 
`action: shell_command.poe108d_port_reboot`
`data: `
  `ip: 192.168.60.15`
  `opcode: 101`
opcode 為 port 的id