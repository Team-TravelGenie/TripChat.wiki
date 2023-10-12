## 1. 최초 채팅화면

- 사용자가 어떤 행동으로 장소검색을 시작하면 되는지 나타내주는 WelcomeMessage와 이미지 업로드 가능하도록 버튼이 보여집니다.

<img src="https://github.com/Team-TravelGenie/TripChat/assets/96489602/9aec3164-867d-4b88-93e1-2e202c5859a3" width="200px">

## 2. 유저가 업로드한 이미지를 활용하여 신뢰도 높은 키워드를 추출

- 사용자가 업로드한 이미지 통해 해당 사진이 명소인지에 대한 검색을 진행합니다. [Google Cloud Vision - Landmark Detection API](https://cloud.google.com/vision/docs/detecting-landmarks?hl=ko)
- 사용자가 업로드한 이미지를 통해 해당 사진에서 신뢰도 상위 키워드를 4개 추출하여 사용자가 선택가능한 TagMessage로 나타냅니다. [Google Cloud Vision - Label Detection API](https://cloud.google.com/vision/docs/labels?hl=ko)
- 추출되어 받아온 영문 키워드들을 번역기 API를 활용하여 한글로 나타낼 수 있도록 구현되어 있습니다. [Naver Developers - Papago Translate API](https://developers.naver.com/docs/papago/README.md)

<img src="https://github.com/Team-TravelGenie/TripChat/assets/96489602/95c84826-f484-4769-8f39-1594e3b087ad" width="200px">

## 3. 유저가 선택한 키워드를 기반으로 OpenAI API에 여행지 추천 요청

- 사용자가 제출한 키워드와 사전에 작성되어있는 프롬프트를 OpenAI API에 전달하여 여행지를 추천받아옵니다. [OpenAI - GPT Chat Completion API](https://platform.openai.com/docs/guides/gpt/chat-completions-api)
- GPT를 통해서 받아온 여행지의 목록을 Tripadvisor Location Photos에 요청하여 여행지 사진을 받아옵니다. [Tripadvisor - LocationPhotos](https://tripadvisor-content-api.readme.io/reference/getlocationphotos)
- Tripadvisor에서 검색이 되지 않는 이미지에 한하여 Google Custom Search를 통해 여행지 사진을 받아옵니다. [Google - Custom Search](https://developers.google.com/custom-search/v1/introduction?hl=ko)

https://github.com/Team-TravelGenie/TripChat/assets/96489602/44bf1eb1-35b9-42b8-bd7b-bf54281ca47c

## 4. 추가적인 질문과 답변을 OpenAI를 통해 수행

- 추가적인 질문과 답변은 [OpenAI - GPT Chat Completion API](https://platform.openai.com/docs/guides/gpt/chat-completions-api) 을 활용하여 수행하도록 구현되어있습니다.

<img src="https://github.com/Team-TravelGenie/TripChat/assets/96489602/83cd914b-a807-4892-a301-1a5a80f91ced" width="200px">

## 5. 대화를 종료하면 사용자의 대화내용을 Local DB에 기록

- Local DB(CoreData)에 저장하여 지난 대화기록을 찾아볼 수 있도록 구현되어있습니다.

<div style="display: flex;">
    <img src="https://github.com/Team-TravelGenie/TripChat/assets/96489602/6234f132-68d4-4d20-8b89-b44a7db9033f" width="200px" style="margin-right: 20px;">
     <img src="https://github.com/Team-TravelGenie/TripChat/assets/96489602/d21f4525-1e96-46fe-a787-d0d63fff87d3" width="200px" style="margin-right: 20px;">
</div>

## 6. 대화를 종료하면 사용자의 대화내용의 일부 및 피드백 사항을 개선목적으로 Remote DB에 기록

- 사용자가 제출한 태그 / 추천장소 / 피드백 사항들을 Remote DB(Firestore)에 재사용을 목적으로 기록하도록 구현되어있습니다.

<div style="display: flex;">
    <img src="https://github.com/Team-TravelGenie/TripChat/assets/96489602/2ffa2fda-ba59-466a-aba0-db375ca82643" width="200px" style="margin-right: 20px;">
     <img src="https://github.com/Team-TravelGenie/TripChat/assets/96489602/aac62c4e-2a45-49aa-bc8c-013d10561e3d" width="900px" style="margin-right: 20px;">
</div>
