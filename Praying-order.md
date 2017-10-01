<select name="val[holy_ordering]" class="holy_ordering form-control" id="holy_ordering">
				<option value="" class="form-control">Phẩm trật</option>
				<option value="1" class="form-control">Giáo Dân</option>
				<option value="2" class="form-control">Tu Sĩ</option>
				<option value="3" class="form-control">Phó Tế</option>
				<option value="4" class="form-control">Linh Mục</option>
				<option value="5" class="form-control" selected="selected">Giáo Mục</option>
				<option value="6" class="form-control">Tổng Giáo Mục</option>
				<option value="7" class="form-control">Hồng Y</option>
				<option value="8" class="form-control">Giáo Hoàng</option>
				<option value="9" class="form-control">Thánh</option>
				</select>

1. Giao Dan
2. Tu Si
3. Pho Te
4. Linh Muc
5. Giao Muc
7. Tong Giao Muc
8. Hong Y
9. Giao Hoang
10. Thanh

$pray_9_1 = str_replace('xxx', $aUserurl['full_name'], Phpfox::getPhrase('user.praying_text_9_1')); //thánh
$pray_9_2 = str_replace('xxx', $aUserurl['full_name'], Phpfox::getPhrase('user.praying_text_9_2'));
$pray_9_3 = str_replace('xxx', $aUserurl['full_name'], Phpfox::getPhrase('user.praying_text_9_3'));
$pray_0_1 = str_replace('xxx', $aUserurl['full_name'], Phpfox::getPhrase('user.')); //giao dan da mat
$pray_0_2 = str_replace('xxx', $aUserurl['full_name'], Phpfox::getPhrase('user.praying_text_0_2'));
$pray_0_3 = str_replace('xxx', $aUserurl['full_name'], Phpfox::getPhrase('user.praying_text_0_3'));
$pray_1_1 = str_replace('xxx', $aUserurl['full_name'], Phpfox::getPhrase('user.praying_text_1_1')); //giao dan cau nguyen
$pray_1_2 = str_replace('xxx', $aUserurl['full_name'], Phpfox::getPhrase('user.praying_text_1_2')); 
$pray_1_3 = str_replace('xxx', $aUserurl['full_name'], Phpfox::getPhrase('user.praying_text_1_3')); 

### Loi nguyen
#1. Nguoi da mat
   praying_text_0_1: Xin Chúa đón nhận linh hồn xxx về hưởng nước thiên nhan của Chúa.
   praying_text_0_2  Xin chứ cho linh hồn xxx được nghĩ yên muôn đời.
   praying_text_0_3 Giêsu Maria Giuse, Con mếm yêu xin cứu rỗi linh hồn xxx.
#2. Nguoi dang song
#   2.1 Cau cho minh
  praying_text_1_1 Xin Chúa chúc lành cho mọi dự định của con hôm nay!
  praying_text_1_2 Con xin dâng mọi sự trong tay Chúa
  praying_text_1_3 Xin cảm tạ Chúa vì muôn ơn lành ngài đã ban cho con!

  # 2.2 Cau cho nguoi khac
  praying_text_2_1: Xin chúa ban muôn ơn lành cho xxx
  praying_text_2_2: Cầu chúc xxx bình an trong Chúa!
  praying_text_2_3: Một ngày mới bình an xxx

#3. Thanh
praying_text_3_1: Lạy thánh xxx xin cầu cho chúng con.
praying_text_3_2  Xin cảm tạ thánh xxx đã thương chuyển cầu cho chúng con
praying_text_3_3  Con xin tạ ơn ngài, lạy thánh xxx.

