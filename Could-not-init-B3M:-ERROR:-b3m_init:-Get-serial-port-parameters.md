1.サーボとの接続が切れている ls /dev/ttyUSB*があるか確認  
->サーボを抜き差し  
2.サーボの権限 ls -l /dev/ttyUSB*で crw-rw----だとダメ  
-> sudo chmod 0666 /dev/ttyUSB*  