해당 문제의 또다른 해결 방법으로 '응답할 때 까지 재요청'을 하는 것입니다.

보통 해당 사이트가 로봇으로 판단한 경우 일정시간(약 10분 이상)이 지나야 요청을 받아주는데

이번 이슈에 경우 재요청시 바로 응답을 해주기 때문에 해당 사이트는 우리가 보내는 요청을 로봇으로 인식하고 있지 않다고 판단하였습니다.

따라서, 해당사이트로 응답이 올 때 까지 재요청을 받는것으로 해결이 가능하다고 생각하였고, 다음과 같이 코드를 작성하였습니다

 `while True: try : JobList_response = requests.get(f'https://apis.data.go.kr/B552474/SenuriService/getJobList?serviceKey=P%2FX6ClUCvMUQWPExEwMla81XkeORZDQJ4l1O6BHKt5R3c51%2BSTGqvZqe9luBBQNwhJiYx%2Fun2AoluaptvRv1gw%3D%3D&pageNo={pageNo}&numOfRows={numOfRows}').text.encode('utf-8') time.sleep(0.5) except: continue break`


해당 방법으론 3000건 이상 적재가 잘 이뤄지고 있는데, 문제가 생기면 바로 수정하겠습니다