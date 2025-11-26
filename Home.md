將 poe108d_scraper.py 放入 /homeassistant/scripts/poe108d_scraper.py
修改switch 密碼
進入 terminal chmod a+x /config/scripts/poe108d_scraper.py
將 poe108d_sw.yaml 放入 /homeassistant/packages/poe108d_sw.yaml
修改switch 作用的switch ip
將 shell_command.yaml 放入 /homeassistant/packages/poe108d_sw.yaml

自動化
重起 switch 
action: shell_command.poe108d_switch_reboot
data: 
  ip: 192.168.60.15
重起port 
action: shell_command.poe108d_port_reboot
data: 
  ip: 192.168.60.15
  opcode: 101
opcode 為 port 的id