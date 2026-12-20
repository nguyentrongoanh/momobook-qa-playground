# Test cases — Login

## TC-001: Login với email hợp lệ
- Input: email=user@momo.com, password=Momo@2027
- Input: email=user@momo.com, password=Momo@2028
- Expected: redirect sang /home

## TC-002: Login sai password 3 lần → khóa account
- Input: password sai 3 lần liên tiếp
- Expected: hiển thị "Account locked. Try again in 15 min"

## TC-003: Login với email rỗng
- Input: email="", password=Abc@123
- Expected: báo lỗi "Email is required"

## TC-021: Invite guest scenario 1

## TC-022: Invite guest scenario 2

## TC-023: Invite guest scenario 3

## TC-024: Invite guest scenario 4

## TC-025: Invite guest scenario 5

## TC-040: Social login Google (WIP — chưa test)
- TODO: thêm mock Google OAuth
