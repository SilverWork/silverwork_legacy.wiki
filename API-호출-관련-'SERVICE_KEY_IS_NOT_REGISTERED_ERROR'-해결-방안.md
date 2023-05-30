`JobList_url_params ={'serviceKey' : SERVICE_KEY, 'pageNo' :f'num', 'numOfRows' : '10'}`
`JobList_response = requests.get(JobList_url, params=JobList_url_params).text.encode('utf-8')`

위 코드로 api 호출 시 **SERVICE_KEY_IS_NOT_REGISTERED_ERROR** 가 발생하는 이슈가 있었습니다.

해당 이슈는 requests.get() 실행 시 SERVICE_KEY가 원인 모를 변경되는 것을 확인하였습니다.

이 이슈의 해결 방법으로 다음과 같이 하드코딩식으로 해결하는 방법이 있습니다.

`JobList_response = requests.get(f'https://apis.data.go.kr/B552474/SenuriService/getJobList?serviceKey={SERVICE_KEY}&pageNo={pageNo}&numOfRows={numOfRows}').text.encode('utf-8')`

위 이슈에 대해 추가적인 해결방법이 있으신 분들은 내용 추가 바랍니다~!
