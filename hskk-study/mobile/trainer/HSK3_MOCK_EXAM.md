# HSK 말하기 3급 실전 모의고사

`index.html`의 **HSK 3급 모의고사** 탭은 새 HSK 체계의 HSK 말하기 3급 흐름을 지원합니다.

- 듣고 따라 말하기: 8문항
- 그림 묘사: 5문항
- 질문 답변: 2문항
- 전체: 15문항, 약 15분(준비 시간 포함)

공식 샘플의 문제·음원·그림은 이 저장소에 포함하지 않습니다. 공식 사이트의 이용 조건을 확인한 뒤, 개인 학습용 자료만 브라우저에서 불러오세요.

## 시험 세트 형식

모의고사 탭의 **세트 양식 받기**로 JSON 뼈대를 내려받습니다. 최종 JSON에는 15문항이 필요하며, 파트별 문항 수는 아래와 같아야 합니다.

```text
listen_repeat: 8
picture_description: 5
answer_questions: 2
```

각 문항은 `item_id`, `part`, `label`, `prompt_ko`, `time_limit_sec`를 포함해야 합니다. 필요할 때 `prompt_hanzi`, `prompt_pinyin`, `audio_url`, `image_url`을 추가합니다. URL은 본인이 사용할 권한이 있는 자료의 URL만 지정합니다.

```json
{
  "schema_version": "hsk-speaking-level-3-test-set-v1",
  "title": "개인 학습용 HSK 말하기 3급 세트",
  "source_url": "공식 샘플 출처 URL",
  "rights_note": "개인 학습용으로만 사용",
  "items": [
    {
      "item_id": "repeat_01",
      "part": "listen_repeat",
      "label": "1부 · 듣고 따라 말하기 1",
      "prompt_hanzi": "문장",
      "prompt_pinyin": "Pinyin",
      "prompt_ko": "음원을 듣고 따라 말하세요.",
      "audio_url": "https://example.invalid/audio.mp3",
      "time_limit_sec": 10
    }
  ]
}
```

JSON은 이 브라우저의 localStorage에만 저장됩니다. AI 피드백과 점수는 연습용이며 공식 HSK 성적이 아닙니다.
