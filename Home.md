Welcome to the cloneTX2 wiki!
クローンTX2
TX2とフラッシュをクローンするには：

次のコマンドを実行して、goldboardファイルシステムパーティションからsystem.imgを読み込みます。
sudo ./flash.sh -r -k APP -G clone.img jetson-tx2 mmcblk0p1

これにより、ディレクトリにclone.imgとclone.img.rawが作成されます。

次のコマンドを使用して、clone.img.rawを/bootloader/system.imgディレクトリにコピーします。
sudo cp clone.img.raw bootloader / system.img

ボードがすでにデフォルトのリリースイメージでフラッシュされている場合は、次のコマンドを使用して、クローンイメージをAPPパーティションにフラッシュします。
sudo ./flash.sh -r -k APP jetson-tx2 mmcblk0p1

ボードがデフォルトのリリースイメージでフラッシュされていない場合は、次のコマンドを使用します。
sudo ./flash.sh -r jetson-tx2 mmcblk0p1
