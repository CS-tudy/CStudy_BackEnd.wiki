# CS 문제에 대한 번호를 선택을 하여 7개의 데이터 정합성 체크

## 고려를 해야되는 상황
- 문제를 풀었을 때 많은 데이터의 정합성을 신경을 써야됩니다.
- 이때 고려해야 되는 상황은 다음과 같습니다.
1. 회원의 랭킹 점수
2. MySQL의 memberQuesiotn의 성공 데이터 정합성
3. MySQL의 memberQuesiotn의 실패 데이터 정합성
4. MongoDB의 ReviewUser의 SuccessQuestion 데이터 정합성
5. MongoDB의 ReviewUser의 FailQuestion 데이터 정합성
6. MongoDB의 ReviewNote의 SuccessQuestion 데이터 정합성
7. MongoDB의 ReviewNote의 FailQuestion 데이터 정합성

## CS 문제에 대한 번호를 선택 코드
```java
  @Override
    @Transactional
    public void choiceQuestion(LoginUserDto loginUserDto, Long questionId, ChoiceAnswerRequestDto choiceNumber) {

        Integer choiceAnswerNumber = questionRepository.findQuestionWithChoicesAndCategoryById(questionId)
                .orElseThrow(() -> new NotFoundQuestionId(questionId)).getChoices().stream()
                .filter(Choice::isAnswer)
                .map(Choice::getNumber)
                .findFirst().orElseThrow();

        log.warn("정답 info {}",choiceAnswerNumber);


        questionRepository.findQuestionWithChoicesAndCategoryById(questionId)
                .orElseThrow(() -> new NotFoundQuestionId(questionId)).getChoices().stream()
                .filter(Choice::isAnswer)
                .forEach(choice -> {
                    if (choice.getNumber() == choiceNumber.getChoiceNumber()) {
                        memberQuestionService.findMemberAndMemberQuestionSuccess(
                                loginUserDto.getMemberId(),
                                questionId,
                                choiceNumber
                        );
                    } else {
                        memberQuestionService.findMemberAndMemberQuestionFail(
                                loginUserDto.getMemberId(),
                                questionId,
                                choiceNumber
                        );
                    }
                });

        questionRepository.findQuestionWithChoicesAndCategoryById(questionId)
                .orElseThrow(() -> new NotFoundQuestionId(questionId)).getChoices().stream()
                .filter(Choice::isAnswer)
                .forEach(choice -> {
                    if (choice.getNumber() == choiceNumber.getChoiceNumber()) {
                        reviewService.solveQuestionWithValid(
                                questionId,
                                choiceNumber.getChoiceNumber(),
                                true,
                                loginUserDto,
                                choiceAnswerNumber);
                    } else {
                        reviewService.solveQuestionWithValid(
                                questionId,
                                choiceNumber.getChoiceNumber(),
                                false,
                                loginUserDto,
                                choiceAnswerNumber
                        );
                    }

                });
        redisPublisher.publish(ChannelTopic.of(RANKING_INVALIDATION), RANKING);
    }

```

- 