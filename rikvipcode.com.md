<div class="container">
        <div id="wrap" style="width: 300px; height: 174px;">
            <div id="canvasWrap" class="disable-tuch">
                <canvas id="buyinCanvas" width="1000" height="563" style="width: 300px; height: 174px; background-size: 300px 174px;"></canvas>
                <canvas id="easelCanvas" width="1000" height="563" style="width: 300px; height: 174px; background-size: 300px 174px;">
                    Trình duyệt của bạn không hỗ trợ HTML5. Tải trình duyệt mới về để chơi nhé.
                </canvas>
            </div>

            <div id="content" class="resizeable disable-tuch" style="zoom: 0.3;">
                <!--header-->
                <div id="divHeader">
                    <h3 class="icon-event"><a href="javascript:;" style="background:url(images/event_3/b5_61x61_a2.gif) no-repeat 0 0"></a><span class="notice"></span></h3>
                    <h3 class="icon icon1" id="back" style="display: none;"><a href="nhan-rik-code">Quay lại</a></h3>
                    <h3 class="icon icon2" id="icShop"><a href="nhan-rik-code" onmouseout="UnTip()" onmouseover="Tip('Cửa hàng')">Cửa hàng</a></h3>
                    <h3 class="icon icon3" id="icConfigGame"><a href="nhan-rik-code" onmouseout="UnTip()" onmouseover="Tip('Cấu hình game')">Cấu hình game</a><span class="notice" style="text-indent:0; display: inline !important">Mới</span></h3>
                    <h3 class="icon icon4" id="icSecurity"><a href="nhan-rik-code" onmouseout="UnTip()" onmouseover="Tip('Két RIK')">Két RIK</a></h3>
                    <h3 class="icon dangnhap"><a id="btn_login" href="javascript:;">Đăng nhập</a></h3>
                    <h3 class="icon dangky"><a id="btn_register" href="javascript:;">Đăng ký</a></h3>
                    <div class="acc">
                        <div class="icon ava" onclick="Profile.openProfileFrame(&quot;profile&quot;);return false;" onmouseout="UnTip()" onmouseover="Tip('Cập nhập hồ sơ')">Cập nhật hồ sơ</div>
                        <div class="accout">
                            <h2 class="dong1" id="accountLabel">Nickname</h2>
							<h2 class="dong1" id="VP" style="font-size: 10px;font-weight: 400;color: yellow;"></h2>
                            <h3 class="dong2">Cấp độ<span class="lv1"><span></span></span></h3>
                        </div>
                    </div>
                    <h3 class="tien1"><a href="nhan-rik-code" class="icon" onmouseover="Tip('Nạp RIK')">Nạp RIK</a><span id="starLabel"></span></h3>
                    <h3 class="tien2"><a href="nhan-rik-code" class="icon" onmouseover="Tip('Nạp Xu')">Nạp Xu</a><span id="coinLabel"></span></h3>
                </div>
                <!--endheader-->
                <!--chosenGame-->
                <div id="chosenGame">
                    <div class="arow1"><a href="javascript:;"></a></div>
                    <div class="arow2"><a href="javascript:;"></a></div>
                    <div class="wrap_item_games">
                        <div class="item_games">
                            <div class="item_game">
                                <a href="#bacay/lobby" class="game_icon bacay">3 CÂY<i class="hot"></i></a>
                                <a href="#xocdia/lobby" class="game_icon xocdia">Xóc đĩa<i class="hot"></i></a>
                            </div>
                            <div class="item_game">
                                <a href="#vuongquocrik/lobby" class="game_icon vuongquocrik">Vương Quốc RIK</a>
                                <a href="#samtruyen/lobby" class="game_icon samtruyen">SẤM TRUYỀN</a>
                            </div>
                            <div class="item_game">
                                <a href="#aivedich/lobby" class="game_icon aivedich">Ai về đích<i class="new"></i></a>
								<a href="#442/lobby" class="game_icon i442"><i class="new"></i></a>
                               
                            </div>
                            <div class="item_game">
                                <a href="#poker/lobby" class="game_icon poker">Poker</a>
								<a href="#loc_solo/lobby" class="game_icon samloc_solo">Sâm lốc - Solo</a>
                            </div>
                            <div class="item_game">
                                <a href="#loc/lobby" class="game_icon samloc">Sâm lốc</a>
                                <a href="#lieng/lobby" class="game_icon lieng">Liêng</a>
                            </div>
                            <div class="item_game">
                                
								 <a href="#sicbo/lobby" class="game_icon sicbo">SICBO</a>
                                <a href="#sodo/lobby" class="game_icon sodo">SỐ ĐỎ</a>
                            </div>
                            <div class="item_game">
                                <a href="#tlmn_dl_solo/lobby" class="game_icon tlmn_dl_solo">Tiến lên miền nam - Solo</a>
                                <a href="#maubinh/lobby" class="game_icon maubinh">MẬU BINH</a>
                            </div>
                            <div class="item_game">
								<a href="#xito/lobby" class="game_icon xito">Xì tố</a>
                                <a href="#tlmn_dl/lobby" class="game_icon tlmn_dl">Tiến lên miền nam</a>
							</div>
                            <div class="item_game">
							<a href="#ro/lobby" class="game_icon roulette">Roulette</a>
                              <!--   <a href="#baccarat/lobby" class="game_icon baccarat disabled comingsoon">Baccarat<i class="comingsoon"></i></a> -->
                                <a href="#blackjack/lobby" class="game_icon blackjack disabled comingsoon">Blackjack<i class="comingsoon"></i></a>
                            </div>
                        </div>
                    <ul class="indicator"><li class="active" data-value="0">1</li><li data-value="1">2</li><li data-value="2">3</li></ul></div>

                    <div>
                        <div class="tour"><a href="javascript:;"></a></div>
                        <div class="icon ban"><a href="https://play.google.com/store/apps/details?id=com.gamebai.rikvip&amp;hl=en" target="_blank">Tải game Android</a></div>
                        <div class="icon thu"><a href="https://itunes.apple.com/app/apple-store/id987811775?pt=117743806&amp;ct=website&amp;mt=8" target="_blank">Tải game iOS</a></div>
                        <div class="icon fan"><a href="https://www.facebook.com/rikvip.com" target="_blank">Fanpage Rikvip.com</a></div>
                        <div class="mail_support" style="padding-right:180px">Build 1.01 - Hotline: 19006988  - </div>
                        <div class="mail_support" itemscope="" itemtype="http://schema.org/Person">Email: <a itemprop="email" href="mailto:hotro@rikvip.com">hotro@rikvip.com</a></div>
                    </div>
                </div>
                <!--endchosenGame-->
                <!-- LOGIN -->
                <div class="popup" id="loginPopup" style="display: none;">
                    <div class="dong"><a href="javascript:;"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                    <h2 class="pop_title">ĐĂNG NHẬP</h2>
                    <div class="register login">
                        <div class="text_hoac" id="loginError"></div>
                        <div class="box2"><input type="text" id="username_login" maxlength="30" placeholder="Tên tài khoản" name=""></div>
                        <div class="box2"><input type="password" id="password_login" maxlength="30" placeholder="Mật khẩu" name=""></div>
                        <div class="box3" id="captcha_block" style="display: none;">
                            <input type="text" id="input_captcha_login" maxlength="3" placeholder="Mã xác nhận" name="">
                            <div class="reset"><a id="captcha_refresh_login" href="javascript:;"></a></div>
                            <img class="ma" id="captcha_image_login" src="img/square.png" alt="Mã xác nhận">
                            <input id="captcha_verify_login" type="hidden">
                            <div class="clear"></div>
                        </div>
                        <div class="dangnhap_p" id="btn-login"><a href="javascript:;"></a></div>
                        <div class="text_acc">
                            <a href="javascript:;" id="btn_reg">Đăng ký</a>
                            <a href="javascript:;" id="link_forgotpass">Quên mật khẩu</a>
                        </div>
                        <div class="clear"></div>
                        <div class="text_hoac" style="margin-top: 40px;">Hoặc đăng nhập bằng</div>
                        <ul>
                            <li><a class="icon face" href="javascript:;">Đăng nhập bằng FB</a></li>
                            <li><a class="icon goo" href="javascript:;">Đăng nhập bằng Google+</a></li>
                        </ul>
                        <div class="clear"></div>
                    </div>
                </div>

                <div class="popup" id="otp_pop" style="display: none;">
                    <div class="dong"><a href="javascript:;"><img height="48" width="48" src="images/dong.png" alt="Close"></a></div>
                    <div class="profile">
                        <div class="gioithieu" style="background: none;">
                            <div class="gt_tit"><span>NHẬP MÃ OTP</span> </div>
                            <p>Bạn đang sử dụng tính năng bảo mật bằng OTP. <br>Vui lòng nhập OTP để đăng nhập</p>
                        </div>
                    </div>
                    <div class="register">
                        <div class="check_list">
                            <select id="ddl_TypeOTP">
                                <option value="1" selected="">SMS OTP</option>
                                <option value="2">App OTP</option>
                            </select>
                        </div>
                        <div class="box2"><input type="password" maxlength="6" id="otp_code" placeholder="Mã OTP" name=""></div>
                        <div class="text_ok" id="descriptionOTP" style="margin-bottom: 10px;border-top: 0px;"></div>
                        <div class="text_hoac" id="errorOTP" style="margin-bottom: 10px;color: red;border-top: 0px;"></div>
                        <input type="hidden" id="otpToken">
                        <div class="dangnhap_p" id="btn-otp"><a style="width: 354px;" href="javascript:;"></a></div>
                        <div class="clear"></div>
                    </div>
                </div>
                <!--  DANG KY TAI KHOAN MOI    -->
                <div class="popup" id="registerPopup" style="display: none;">
                    <div class="dong"><a href="javascript:;"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                    <h2 class="pop_title">ĐĂNG KÝ</h2>

                    <div class="register">
                        <div class="text_hoac" id="regError"></div>
                        <div class="box2"><input type="text" id="username_reg" maxlength="18" placeholder="Tên tài khoản" name=""></div>
                        <div class="box2"><input type="password" id="password_reg" maxlength="30" placeholder="Mật khẩu" name=""></div>
                        <div class="box2"><input type="password" id="password2_reg" maxlength="30" placeholder="Nhập lại mật khẩu" name=""></div>
                        <div class="box3" id="captcha_block_register">
                            <input type="text" id="input_captcha_register" maxlength="3" placeholder="Mã xác nhận" name="">
                            <div class="reset"><a id="captcha_refresh_register" href="javascript:;"></a></div>
                            <img class="ma" id="captcha_image_register" src="img/square.png" alt="Mã xác nhận">
                            <input id="captcha_verify_register" type="hidden">
                            <div class="clear"></div>
                        </div>
                        <div class="text_ok"><input id="chkdieukhoan" type="checkbox" value="" name=""> <label for="chkdieukhoan">Đồng ý với</label> <a href="javascript:;" id="lnkdieukhoan"><span>điều khoản sử dụng tài khoản</span></a></div>
                        <div class="dangky_p"><a id="btn-signup" href="javascript:;"></a></div>
                        <div class="clear"></div>
                        <!-- <div class="sms"><a href="#"><span>Đăng ký nhanh bằng SMS</span></a></div> -->
                        <div class="text_hoac">Hoặc đăng nhập bằng</div>
                        <ul>
                            <li><a class="icon face" href="javascript:;">Đăng nhập bằng FB</a></li>
                            <li><a class="icon goo" href="javascript:;">Đăng nhập bằng Google+</a></li>
                        </ul>
                        <div class="clear"></div>
                    </div>
                </div>

                <!-- QUEN MK-->
                <div class="popup" id="forgotPassword" style="display: none;">
                    <div class="dong"><a href="javascript:;"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                    <h2 class="pop_title">QUÊN MẬT KHẨU</h2>
                    <div class="nap_ket getpass" id="viewReset">
                        <div class="register fl">
                            <div class="check_list">
                                <select id="ddlforgotpass">
                                    <option value="email" selected="selected">Lấy lại mật khẩu bằng email</option>
                                    <option value="sms">Lấy lại mật khẩu bằng SMS</option>
                                </select>
                            </div>
                            <div id="pnEmail">
                                <div class="box2 pt1">
                                    <input type="text" id="txtEAccount" maxlength="18" placeholder="Tên tài khoản" name="">
                                </div>
                                <div class="box2 pt1">
                                    <input type="text" id="txtEEmail" maxlength="100" placeholder="Email" name="">
                                </div>
                                <div class="box4 pt2" style="display:none"> Tài khoản: <span id="lblEAccountName"></span> </div>
                                <div class="box4 pt2" style="display:none"> Email: <span id="lblEEmail"></span> </div>
                                <div class="box2 pt2" style="display:none">
                                    <input type="text" id="txtEOtp" maxlength="15" placeholder="Mã bảo mật" name="">
                                </div>
                                <div class="box2 pt2" style="display:none">
                                    <input type="password" id="txtEPassword" maxlength="30" placeholder="Mật khẩu mới" name="">
                                </div>
                                <div class="box2 pt2" style="display:none">
                                    <input type="password" id="txtERePassword" maxlength="30" placeholder="Nhập lại mật khẩu mới" name="">
                                </div>
                                <div class="box3">
                                    <input type="text" id="txtECaptcha" maxlength="4" placeholder="Mã xác nhận" name="">
                                    <div class="reset"><a href="javascript:;"></a></div>
                                    <div class="ma"></div>
                                    <div class="clear"></div>
                                </div>
                                <div class="dangky_p">
                                    <button class="button_p pb1">LẤY LẠI MẬT KHẨU</button>
                                    <button class="button_p pb2" style="display:none">LẤY LẠI MẬT KHẨU</button>
                                </div>
                            </div>
                            <div id="pnSMS" style="display:none">
                                <div class="box2">
                                    <input name="" id="txtSAccount" maxlength="18" placeholder="Tên tài khoản" type="text">
                                </div>
                                <div class="box2">
                                    <input name="" placeholder="Mã xác thực" maxlength="9" id="txtSOTP" type="text">
                                </div>
                                <div class="box2">
                                    <input name="" placeholder="Mật khẩu mới" maxlength="30" id="txtSPassword" type="password">
                                </div>
                                <div class="box2">
                                    <input name="" placeholder="Nhập lại mật khẩu mới" maxlength="30" id="txtSRePassword" type="password">
                                </div>
                                <div class="box3">
                                    <input name="" placeholder="Mã xác nhận" maxlength="4" id="txtSCaptcha" type="text">
                                    <div class="reset"><a href="javascript:;"></a></div>
                                    <div class="ma"></div>
                                    <div class="clear"></div>
                                </div>
                                <div class="dangky_p">
                                    <button class="button_p pb1">LẤY LẠI MẬT KHẨU</button>
                                </div>
                                <div class="clear"></div>
                            </div>
                            <div class="clear"></div>
                        </div>
                        <div id="ruleEmail" class="menhgia rule">
                            <div class="text_do" style="display:none">Vui lòng kiểm tra email để lấy mã bảo mật</div>
                            <h3>Quy định</h3>
                            <p>
                                Lấy lại mật khẩu bằng email:
                            </p>
                            <p>
                                Lưu ý: Để thực hiện chức năng lấy mật khẩu bằng email, bạn cần phải kích hoạt bảo mật bằng Email.
                            </p>
                        </div>
                        <div id="ruleSMS" class="menhgia rule" style="display:none">
                            <div class="text_do" style="display:none">Vui lòng kiểm tra tin nhắn để lấy mã bảo mật</div>
                            <h3>Quy định</h3>
                            <p>  Lấy lại mật khẩu bằng SMS:</p>
                            <p>
                                Lưu ý: Để thực hiện chức năng lấy mật khẩu bằng SMS, bạn cần phải kích hoạt bảo mật bằng SMS.
                            </p>
                            <p>Bước 1: Soạn tin <strong style="color:#ff0">RIK OTP</strong> gửi <strong style="color:#ff0">8095</strong> để nhận mã xác thực</p>
                            <p>Bước 2: Nhập các thông tin theo yêu cầu và thực hiện đổi mật khẩu.</p>
                        </div>
                        <div class="clear"></div>
                    </div>
                    <div style="display: none;" id="viewResult" class="nap_ket">
                        <div class="clear"></div>
                        <h1 style="color: rgb(0, 153, 255); text-align: center;display:block !important">Chúc mừng bạn đã lấy lại mật khẩu thành công</h1>
                        <!-- end payment-->
                        <div class="clear"></div>
                    </div>
                </div>

                <!--DOI MK-->
                <div class="popup" id="changePassword" style="display: none;">
                    <div class="dong"><a href="javascript:;"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                    <h2 class="pop_title">ĐỔI MẬT KHẨU</h2>
                    <div class="register">
                        <div class="text_hoac" id="changepassError"></div>
                        <div class="box2"><input name="" type="password" id="changepass_oldpass" placeholder="Mật khẩu cũ"></div>
                        <div class="box2"><input name="" type="password" id="changepass_newpass" placeholder="Mật khẩu mới"></div>
                        <div class="box2"><input name="" type="password" id="changepass_renewpass" placeholder="Nhập lại mật khẩu"></div>
                        <div class="box3" id="captcha_block_register">
                            <input type="text" id="input_captcha_changepass" maxlength="3" placeholder="Mã xác nhận" name="">
                            <div class="reset"><a id="captcha_refresh_changepass" href="javascript:;"></a></div>
                            <img class="ma" id="captcha_image_changepass" src="img/square.png" alt="Mã xác nhận">
                            <input id="captcha_verify_changepass" type="hidden">
                            <div class="clear"></div>
                        </div>
                        <div class="dangky_p"><button class="button_p" id="btn_changepass">ĐỔI MẬT KHẨU</button></div>
                        <div class="clear"></div>
                        <div class="clear"></div>
                    </div>
                </div>

                <!-- CAP NHAT THONG TIN-->
                <div class="popup" id="updateInfo" style="display: none;">
                    <div class="dong"><a href="javascript:;"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                    <h2 class="pop_title">CẬP NHẬT THÔNG TIN TÀI KHOẢN</h2>
                    <div class="register">
                        <div class="text_do" id="changepassError"></div>
                        <div class="text_trang">(*) thông tin bắt buộc</div>
                        <div class="box2">
                            <span class="rbox" id="rbox_updateInfo">*</span>
                            <input name="" type="text" id="nickName_updateInfo" maxlength="12" placeholder="Tên nhân vật">
                        </div>
                        <div class="box2"><input name="" id="cmnd_updateInfo" maxlength="12" type="text" placeholder="Số CMTND"></div>
                        <div class="box2"><input name="" id="email_updateInfo" maxlength="100" type="text" placeholder="Email"></div>
                        <div class="box2"><input name="" id="mobile_updateInfo" maxlength="15" type="text" placeholder="Điện thoại"></div>
                        <div class="text_trang">Cập nhật tài khoản: xác thực tài khoản, hỗ trợ giải quyết khiếu nại nhanh chóng</div>
                        <div class="dangky_p"><button class="button_p" id="btn_updateInfo">CẬP NHẬT</button></div>
                        <div class="clear"></div>
                        <div class="clear"></div>
                    </div>
                </div>

                <!--lobby-->
                <div id="lobby" class="chonban">
                    <div class="chat" id="lobbyChat">
                        <ul class="tap1">
                            <li><a href="javascript:;" class="world">Thế giới</a></li>
                            <li><a href="javascript:;" class="lobby chon">Phòng chờ</a></li>
                        </ul>
                        <div class="slimScrollDiv" style="position: relative; overflow: hidden; width: 100%; height: 370px;"><div class="noidung" style="overflow: hidden; width: 100%; height: 370px;">
                        </div><div class="slimScrollBar" style="width: 7px; position: absolute; top: 0px; opacity: 0.4; display: block; border-radius: 7px; z-index: 99; right: 1px; background: rgb(90, 48, 124);"></div><div class="slimScrollRail" style="width: 7px; height: 100%; position: absolute; top: 0px; display: none; border-radius: 7px; opacity: 0.2; z-index: 90; right: 1px; background: rgb(51, 51, 51);"></div></div>
                        <div class="ochat"><input name="" maxlength="100" id="txtboxchatportal" type="text"> <button id="btnchatportal">GỬI</button><a href="javascript:;" style="display: none; position: relative;color: #ff0;font-size: 140%;float: right;top: -60px;">...</a></div>
                    </div>
                    <!-- chat -->

                    <div class="banchoi">
                        <div class="ban_tit">
                            <div class="tap4" id="chooseRoomType">
                                <div><a id="btnGameVip" href="javascript:;" data-select="0">Bàn VIP</a></div>
                                <div><a id="btnGameNormal" href="javascript:;" data-select="1">Bàn thường</a></div>
                            </div>
                            <span id="gameTitle">3 CÂY</span>
                            <div class="clear"></div>
                        </div>
                        <div id="listRoomType">
                            <div style="display: none;">
                                <ul class="vaoban2"></ul>
                            </div>
                            <div style="display: none;">
                                <ul class="vaoban1"></ul>
                            </div>
                        </div>
                        <div class="clear"></div>
                    </div>
                    <!-- banchoi -->

                    <div class="top">
                        <div class="tit_top">
                            <h2>
                                <a id="btnArrow" href="javascript:;" class="vao"></a>
                                BẢNG XẾP HẠNG
                            </h2>
                        </div>
                        <table id="divLeaderboard" width="100%" border="0" cellspacing="0" cellpadding="0" class="top_bang">
                            <thead>
                                <tr>
                                    <td>TOP</td>
                                    <td>Avatar</td>
                                    <td>NickName</td>
                                    <td class="bigTop">
                                        <select name="" id="drlLeaderBoardType">
                                            <option value="1">Rik</option>
                                            <option value="0">Xu</option>
                                        </select>
                                    </td>
                                    <td class="bigTop">Chứng thực</td>
                                </tr>
                            </thead>

                        </table>
                        <div class="lever">
                            <table id="tblUserLeaderboard" width="100%" border="0" cellspacing="0" cellpadding="0" class="top_bang"></table>
                        </div>

                    </div>
                    <!-- chat -->
                    <div class="clear"></div>
                </div>
                <!--endlobby-->
                <!--tao ban-->
                <div id="createRoom" class="popup" style="display: none;">
                    <div class="dong"><a href="#"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                    <div class="taoban">
                        <div id="createRoomContent">
                        </div>
                        <div class="text_hoac" id="createRoomMessage"></div>
                        <div class="button_tb">
                            <p>&nbsp;</p>
                            <button id="btnCreateRoomDone">TẠO BÀN</button>
                            <button id="btnCreateRoomCancel">HỦY BỎ</button>
                        </div>
                        <div class="clear"></div>
                    </div>
                </div>
                <!--end tao ban-->
                <!--chon ban-->
                <div id="enterRoom" class="popup" style="display: none;">
                    <div class="dong"><a href="javascript:;"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                    <div class="taoban">
                        <div class="box_tb"><p>Mã bàn</p><input id="enterRoomCode" name="roomCode" type="text" maxlength="10" placeholder="Nhập mã bàn"></div>
                        <div class="box_tb"><p>Mật khẩu</p><input id="enterRoomPas" name="password" maxlength="30" type="password" placeholder="Nhập mật khẩu"></div>
                        <div class="text_hoac" id="enterRoomMessage"></div>
                        <div class="button_tb">
                            <p>&nbsp;</p>
                            <button id="btnEnterRoomDone">CHỌN BÀN</button>
                            <button id="btnEnterRoomCancel">HỦY BỎ</button>
                        </div>
                        <div class="clear"></div>
                    </div>
                </div>
                <!--end chon ban-->
            </div>

            <section class="resizeable disable-tuch" id="wrapGame" style="zoom: 0.3;">
                <div id="menuButton">
                    <button id="btn-menu">Menu</button>
                    <ul class="display-menu-game" id="btn-menu-area">
                        <li>
                            <a href="javascript:;" class="i-back" id="btn-quit">
                                <span></span><p>Rời bàn</p>
                            </a>
                        </li>
                        <li>
                            <a href="javascript:;" class="i-guide" id="btn-help">
                                <span></span><p>Hướng dẫn</p>
                            </a>
                        </li>
                        <li>
                            <a href="javascript:;" class="i-setting" id="btn-setting">
                                <span></span><p>Cài đặt</p>
                            </a>
                        </li>
                        <li>
                            <a href="javascript:;" class="i-charge" id="btn-topup">
                                <span></span><p>Nạp tiền</p>
                            </a>
                        </li>
                        <li>
                            <a href="javascript:;" class="i-buy" id="btn-buy">
                                <span></span><p>Mua Xu</p>
                            </a>
                        </li>
                        <li>
                            <a href="javascript:;" class="i-help" id="btn-support">
                                <span></span><p>Trợ giúp</p>
                            </a>
                        </li>
                    </ul>
                    <button id="btn-chat">Chat</button>
                    <button id="chip_button">Buy chips</button>
                    <div class="icon-event"><a href="javascript:;" style="background:url(images/event_3/b5_61x61.gif) no-repeat 0 0"></a><div class="notice"></div></div>
                </div>
                <div id="gameButton">
                    <button id="startGame">Bắt đầu</button>
                    <button id="sortCards">Xếp</button>
                    <button id="getCard">Bốc</button>
                    <button id="dropCard">Đánh</button>
                    <button id="unchooseCard"></button>
                    <button id="eatCard">Ăn</button>
                    <button id="downCardsAuto">Hạ tự động</button>
                    <button id="downCards">Hạ</button>
                    <button id="sendCards">Gửi</button>
                    <button id="u">Ù</button>
                    <button id="endGame">Đóng</button>
                    <button id="endTurn">Bỏ lượt</button>
                    <button id="baoSam">Báo sâm</button>
                    <button id="boSam">Bỏ lượt</button>
                    <button id="xalang">Xả láng</button>
                    <button id="to">Tố</button>
                    <button id="theo">Theo</button>
                    <button id="theoall">Theo tất</button>
                    <button id="nhuong">Theo tất</button>
                    <button id="down">Dưới</button>
                    <button id="chiu">Chíu</button>
                    <button id="bochiu">Chíu</button>
                    <button id="tracua">Trả cửa</button>
                    <div class="MoneyTheo"></div>
                    <div class="MoneyTo"></div>
                    <button id="btnHelp" onclick="$('#imgHelp').toggle();return false;">Help</button>
                    <button id="imgHelp" onclick="return false;">Help</button>
                    <button id="finish" onclick="App.game.finishSort();">Hoàn thành</button>

                    <button id="btn_allin" class="poker-button">Tất tay</button>
                    <button id="btn-bet" class="poker-button">Tố</button>
                    <button id="btn-flip" class="poker-button">Lật bài</button>
                    <button id="btn-raise" class="poker-button">Tăng cược</button>
                    <button id="btn-call" class="poker-button">Theo</button>
                    <button id="btn-check" class="poker-button">Xem</button>
                    <button id="btn-fold" class="poker-button">Bỏ</button>

                    <button id="xito_btn_allin" class="xito-button"></button>
                    <button id="xito-btn-bet" class="xito-button"></button>
                    <button id="xito-btn-theo" class="xito-button"></button>
                    <button id="xito-btn-up" class="xito-button"></button>
                    <button id="btn-nhuong" class="xito-button"></button>
                    <div id="xito-sub-button">
                        <button id="btn-1" class="xito-button sub-action"></button>
                        <button id="btn-14" class="xito-button sub-action"></button>
                        <button id="btn-12" class="xito-button sub-action"></button>
                        <button id="btn-x2" class="xito-button sub-action"></button>
                        <button id="btn-tatca" class="xito-button sub-action"></button>
                    </div>
                </div>

                <div id="chat" class="popup chat" style="display: none;">
                    <ul class="tap1">
                        <li><a href="javascript:;" class="world">Thế giới</a></li>
                        <li><a href="javascript:;" class="lobby">Phòng chờ</a></li>
                        <li><a href="javascript:;" class="room chon">Bàn chơi</a></li>
                    </ul>
                    <div class="dong close" style="right: 50px;"><a href="javascript:;"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                    <div class="input-append">
                        <div class="pre-text"></div>
                        <div class="emoticon line1"></div>
                        <div class="slimScrollDiv" style="position: relative; overflow: hidden; width: 100%; height: 370px;"><div id="chat-content" style="overflow: hidden; width: 100%; height: 370px;"></div><div class="slimScrollBar" style="width: 7px; position: absolute; top: 0px; opacity: 0.4; display: block; border-radius: 7px; z-index: 99; right: 1px; background: rgb(90, 48, 124);"></div><div class="slimScrollRail" style="width: 7px; height: 100%; position: absolute; top: 0px; display: none; border-radius: 7px; opacity: 0.2; z-index: 90; right: 1px; background: rgb(51, 51, 51);"></div></div>
                        <div id="chatTextBox">
                            <input class="span2" maxlength="100" type="text" placeholder="Nhập nội dung">
                            <div id="sendMessage"></div>
                            <div id="showText" class="active"></div>
                            <div id="showEmoticon"></div>
                        <a href="javascript:;" style="display: none; position: relative;color: #ff0;font-size: 140%;float: right;top: -60px;">...</a></div>
                    </div>
                </div>

                <div id="popupSetting" class="popup" style="display: none;">
                    <div class="dong"><a id="settingDone" class="done"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                    <div class="cai_dat">
                        <div class="title_cd">CÀI ĐẶT</div>
                        <div class="dong3">
                            <p>
                                <img id="avatarSetting">
                            </p>
                            <div style="float:left; width: 50%;">
                                <p id="usernameSetting">Tên đăng nhập</p>
                                <p id="nicknameSetting" style="font-size: 30px;    font-family: 'Roboto-Black', Arial, Helvetica, sans-serif;    line-height: 42px;">nick_name</p>
                                <p>
                                    <a href="javascript:;" id="btnSettingProfile" style="color: #fff">Xem hồ sơ</a> &nbsp;&nbsp;&nbsp;
                                    <a href="javascript:;" id="btnSettingChangePass" style="color: #fff">Đổi mật khẩu</a>
                                </p>
                            </div>
                            <div class="clear"></div>
                        </div>
                        <div class="dong3"><p>&nbsp;</p><span><button id="btnSettingLogout" class="but1">THOÁT</button></span><div class="clear"></div></div>
                        <div class="dong3"><p>Rung</p><span><button id="btnSettingVibration" class="but2 disabled" style="float:left">TẮT</button></span><div class="clear"></div></div>
                        <div class="dong3"><p>Âm thanh</p><span><button id="btnSettingSound" class="but2" style="float:right">BẬT</button></span><div class="clear"></div></div>
                    </div>
                </div>

                <!--DKSD-->
                <div class="popup" id="helpFrm" style="display: none;">
                    <div class="dong" id="closedksd"><a href="javascript:;"><img alt="close" src="images/dong.png" width="48" height="48"></a></div>
                    <ul class="tap" id="helpTab">
                        <li><a href="javascript:;" data-select="0" id="helpTabTitle" class="chon">Điều khoản sử dụng</a></li>
                    </ul>
                    <div class="content-guide" id="helpContent">
                    </div>
                </div>

                <div id="popup" class="popup" style="display: none;">
                    <div class="profile">
                        <div class="dong"><a href="javascript:;" id="btnClose"><img alt="Close" src="images/dong.png" width="48" height="48"></a></div>
                        <div class="clear"></div>
                        <div class="gioithieu" style="background: none;height: 180px;">
                            <div class="gt_tit"><span>Thông báo</span> </div>
                            <p id="popupmessage">Đây là nội dung thông báo</p>
                        </div>
                        <div class="clear"></div>
                        <ul class="tap" style="background: none;">
                            <li><a href="javascript:;" id="btnMessageDone" class="chon">Đồng ý</a></li>
                            <li><a href="javascript:;" id="btnMessageCancel" class="chon">Hủy bỏ</a></li>
                        </ul>
                    </div>
                </div>
                <div class="vipcodebox"><a href="javascript:;" id="vipcode"><img src="images/vipcode.gif" alt="vipcode"></a></div>
                <div class="giftcodebox">
				<a href="javascript:;" id="giftcode"><img src="images/giftcode.jpg" alt="giftcode"></a>
				<a href="http://rikclub.com/tin-tuc/42/chuoi-su-kien-bum5---toi-thay-1-ty-tren-rikvip" style=" display: block;-webkit-animation-name: thumb;-webkit-animation-duration: 400ms;-webkit-transform-origin: 50% 50%;-webkit-animation-iteration-count: infinite;-moz-animation-iteration-count: infinite;-o-animation-iteration-count: infinite;-moz-animation-name: thumb;-moz-animation-duration: 400ms;-moz-transform-origin: 50% 50%;-o-transform-origin: 50% 50%;-o-animation-timing-function: linear;" target="_blank" id="eventX2box"><img src="images/iconX2.jpg" alt="eventX2box"></a>
				</div>
				<!-- <div class="eventX2box"><a href="http://rikclub.com/tin-tuc/35/vippoint" target="_blank" id="eventX2box"><img src="images/iconX2.jpg" alt="eventX2box"></a></div>  -->
            <div class="circle">    <div class="icon ring">        <a href="javascript:;" onclick="commonGame.showhide('gameMiniPoker'); return false;" class="menuItem minipoker" onmouseout="UnTip()" onmouseover="Tip('Mini Poker')">Mini Poker</a>        <a href="javascript:;" onclick="Event.openEventFrame(); return false;" class="menuItem vqmm" onmouseout="UnTip()" onmouseover="Tip('Vòng quay may mắn')">Vòng quay may mắn</a>        <a href="javascript:;" onclick="CrabFishGame.ShowGUICrabFish();" class="menuItem crabfish" onmouseout="UnTip()" onmouseover="Tip('Bầu cua')">Bầu cua</a>        <a href="javascript:;" onclick="commonGame.showhide('gameTaiXiu'); return false;" class="menuItem taixiu" onmouseout="UnTip()" onmouseover="Tip('Tài xỉu')">Tài xỉu</a>        <a href="javascript:;" onclick="commonGame.showhide('gameHighLow'); return false;" class="menuItem highlow" onmouseout="UnTip()" onmouseover="Tip('Cao thấp')">Cao thấp</a>        <a href="javascript:;" onclick="commonGame.showhide('gameLiveEvent'); return false;" class="menuItem liveevent" onmouseout="UnTip()" onmouseover="Tip('Cao cầu')">Cao cầu</a>        <a href="javascript:;" onclick="Inbox.openInboxFrame(); return false;" class="menuItem inbox" onmouseout="UnTip()" onmouseover="Tip('Hòm thư')">Hòm thư</a>        <a href="javascript:;" onclick="commonGame.showhide('slotGod'); return false;" class="menuItem phucsinh" onmouseout="UnTip()" onmouseover="Tip('Phục sinh')">Phục sinh</a>        <a href="javascript:;" onclick="commonGame.showhide('Lottery', 'gameLottery'); return false;" class="menuItem xoso" onmouseout="UnTip()" onmouseover="Tip('Xổ số')">Xổ số</a>    </div>    <a href="javascript:;" class="center"></a>    <div class="pulse1"></div>    <div class="pulse2"></div></div></section>

            <div class="bgOverlay" style="display: none;"></div>
        </div>
    </div>![https://mail.google.com/mail/u/0/#spam/1545dd85c2b67032](https://mail.google.com/mail/u/0/#spam/1545dd85c2b67032)