# Pitch Script

- Background
  I’m the presenter JaeHyuk and I’ll start our presentation.

  Which number comes first in your mind when you are involved in an accident such as theft or fire?
  It would probably be the emergency control room number for each country, such as 911 or 999.

  According to NENA, the 911 association of the United States, 911 receives about 240 million calls each year. Among them, Baltimore has received approximately 90,000 calls each month for the past three years, with an average of 150 calls per day for each operator.

  While receiving such reports, there were 117 types of catastrophic accidents and 58 first aid methods classified in 911. In a disaster situation, it was not easy for a worker to quickly sort out the situation and **remember the appropriate manual** accordingly.

  Environment of the control room also made it difficult to receive emergency call accurately. The staff in charge of the control room should **receive the report and at the same time enter the main contents into the program**. The worker must keep the caller calm and understand the required information, but it is difficult to **concentrate solely on the phone call** with the caller.

  In this environment, the problem of **bungled handling** of the emergency control room is repeated many times not only in the United States but also all over the world. According to Scottish police, 202 emergency call response problems occurred in 2016. A senior police official said it was the result of a human error. Also in Australia, the operator was unable to properly handle the call, thereby weakening the beliefs of the emergency zero system and causing anger.

  So we organized E-CALL in order to help the staffs in charge of the control room to have an accurate report and response. E-CALL is a system that automatically inputs and analyzes the contents of a call, and recommends the appropriate manual to the worker.

  ```
  여러분은 절도, 화재 등의 사건에 처했을 때 어떤 번호가 가장 먼저 떠오르십니까?
  아마 112 혹은 119일 것입니다.

  최근 3년 동안의 평균 신고접수는 112는 약 1900만건, 119는 1500만건에 달한다고 합니다.
  이처럼 많은 신고전화를 받지만, 근무자는 다양한 사고 종류와 응급처치법으로 인하여 상황을 신속하게 분류하고 그에 따른 적절한 매뉴얼을 기억하기가 쉽지 않습니다.
  또한 상황실 근무자는 신고 접수를 받으며 동시에 주요 내용을 프로그램에 입력해야 합니다.
  근무자는 신고자를 침착하게 유지시키며 필수 정보를 파악해야 하지만, 신고자와의 전화통화에만 온전히 집중하기 어려웠습니다.

  그래서 저희는 상황실 근무자를 도와 정확한 신고접수 및 대응이 이뤄지도록 하기 위하여 E-CallAssistant를 기획했습니다. E-CallAssistant는 신고전화 내용을 자동으로 입력하고, 분석하여 적절한 대응 매뉴얼을 근무자에게 추천해주는 시스템입니다.
  ```

- Process

  Let me tell you the process of E-CALL.

  When an emergency report is received, the program will receive the initial situation. At this time, **the contents of the call are recorded in real time and the necessary information is filled in the corresponding category**.

  In addition, we also **analyze the report through deep learning**. According to the result of analysis, report contents are classified by category and corresponding manual is displayed on the screen.

  When the situation is grasped, dispatch instructions are given to the dispatch crew. At this time, if there is an injured person at the accident scene, you can tell the caller **response procedures before the rescue team will arrive** so that the injured person can receive first aid treatment.

  The statements of the caller and the analyzed reports are **stored and managed in the Azure Database**. E-CALL is implemented with C# WPF.

  ```
  그러면 E-CallAssistant의 프로세스를 말씀드리겠습니다.
  긴급신고가 들어오면, 프로그램을 통해 최초 상황을 접수하게 됩니다.
  이때, 실시간으로 통화내용이 기록되고 필수적인 정보들을 해당하는 항목란에 채워줍니다.
  또한, 신고 내용을 딥러닝을 통해 분석합니다. 분석한 결과에 따라 신고내용을 카테고리 별로 구분하고, 그에 따른 적절한 대응 매뉴얼이 화면에 제시됩니다.
  신고절차가 완료되면 신고자의 진술 내용과 분석된 신고내용은 AzureDatabase에 저장되고 관리됩니다.
  ```

- Demonstration

  Then, we will demonstrate how this E-CALL actually works.
  I'll play a pre-recorded emergency call, and act like an operator who deals with the situation.

  We will also demonstrate another situation to show how E-Call classifies other category.

  Also you can see whole situation status in real time through the graph.

  ​

- Function and technology

  I will talk about the function and major technology of our project.

  1. Speech recognition and text analysis

  Based on the Azure Bing Speech API, we **recognized real-time conversations and converted them into text**. In addition, we used text analysis API to extract core phrases and morphological analysis. Analyzed content is used **to identify essential information such as location**, or used for subsequent Cosine Similarity Extraction and CNN Text Classification.

  ```
  저희 서비스의 기능 및 주요 기술력에 대해 말씀드리겠습니다.
  저희는 MicrosoftAzure 및 GoogleCloud의 API를 이용하여 통화내용을 실시간으로 인식하고 텍스트 분석 및 분류를 했습니다.
  분석된 내용은 장소와 같은 필수적인 정보 파악에 사용되거나 뒤의 코사인 유사도 추출 및 CNN문장분류를 위해 사용됩니다.
  ```

  2. Algorithm for Improving Sentence Accuracy

  Text that is converted from speech is not distinguished by a sentence. So we **separated the sentence** based on each part of speech and understood the exact meaning.

  In addition, Word2Vec model was created by Word Embeddings from the words extracted from various categories of news articles. We used the Skip-Gram algorithm to map words closer to each other, which is more relevant to the current word. Then, we **calculated the Cosine Similarity of Word2Vec model words and extracted words that did not fit the context**.

  **The extracted word should be corrected with the appropriate word**. We used the Edit Distance Algorithm to determine the similarity of the two strings, making a list of error words and words with small edit distances. We tried to assign word lists into existing sentences one by one, and selected word with the highest Cosine Similarity average to correct sentences.

  ```
  고친 대본인데 여기에 내용 좀 더 있음
  Text that is converted from speech is not distinguished by a sentence. So we separated the sentence based on each part of speech and understood the exact meaning. We created a Word2Vec model by Skip-Gram algorithm, which determines the relevance between words depending on how close they are.  Then with the Word2Vec model we calculated the Cosine Similarity of words and extracted words that did not fit the context. We used Edit Distance Algorithm to correct inappropriate word. We made words list which has small edit distance results compared to the error word. And by assigning each word into existing sentences, we selected word with the highest Cosine Similarity value.
  ```

  ```
  음성을 인식하여 변환된 텍스트는 문장과 문장이 구분되지 않습니다.
  저희는 각 품사를 바탕으로 문장을 구분한 후 마침표를 찍어 정확한 의미 파악을 했습니다.
  또한, 다양한 카테고리의 뉴스기사로부터 뽑아낸 단어들을 WordEmbedding하여 Word2Vec 모델을 생성했습니다.
  그리고 Word2Vec 모델 단어들의 코사인 유사도를 계산하여 문맥에 맞지 않는 단어를 추출했습니다.

  추출된 오류 단어는 본래 단어로 교정해야 합니다.
  두 문자열의 유사도를 판단하는 편집거리 알고리즘을 사용하여 오류 단어와 편집거리가 작은 단어들을 리스트로 만들었습니다.
  기존의 문장에 단어 리스트들을 대입해보면서 가장 코사인 유사도 평균이 높은 단어를 선정하여 문장을 교정했습니다.
  ```

  3. CNN Text Classification

  The contents of the input report should be classified according to the category. We have **created training data** by distinguishing news articles from the British Guardian over the past decade **in six categories**: disaster, fire, traffic accidents, and so on. **Deep learning** was done **through the CNN model** which has high accuracy in analyzing and distinguishing sentences. Through the CNN network layers, training data is expressed in matrices and Convolutional transformations are performed in various sizes. Then, we went through Max Pooling, dropout regularization, and softmax layer to find out what happened.

  With the current model, the declared categories have been identified with an **accuracy of 95%**, and we can have higher accuracy if we use **actual emergency reporting data** and use it as training data.

  ```
  정확도가 높아진 신고 내용은 카테고리에 맞게 구분되어야 합니다.
  저희는 지난 10년동안의 가디언 뉴스기사를 재난, 화재, 교통사고 등 총 6개의 카테고리로 구분하여 학습데이터로 생성했습니다.
  문장을 분석하고 구분하는데 높은 정확도를 보이는 CNN 모델을 통해 딥러닝 학습을 시켰습니다.
  CNN 네트워크 레이어를 거치면서 특징을 추출하여 어떤 사건인지 결과를 도출했습니다.

  현재 모델을 통해 95%의 정확도로 신고 카테고리가 구분되었고, 실제 긴급신고 데이터를 확보하여 학습데이터로 사용한다면 더 높은 정확도를 보일 수 있습니다.
  ```

- Expandability

  **At present,** **there is no reporting system** like E-CALL that inputs voice contents in real time and suggests countermeasures through deep learning **in the world**.

  In addition to the US 911, the UK 999 employs people who are good at keyboard input or IT skills as emergency center personnel. However, according to Gregory, a 999 operations officer, they **can’t ask professional questions or give advice**, but simply deliver the current situation to the police, the fire department, and so on.

  If E-CALL is applied to the emergency control room all over the world, the worker **will take the appropriate action** to the caller and **quick action** could be possible.

  ```
  현재 국내 뿐만 아니라 전 세계적으로도 E-CallAssistant와 같이 실시간으로 음성 내용을 입력하고, 딥러닝을 통해 대응방안을 제시해주는 신고시스템은 존재하지 않았습니다.
  미국 911뿐만 아니라 영국 999는 키보드 입력이나 IT능력이 우수한 사람을 응급센터요원으로 채용합니다.
  하지만 999 운영실무자 Gregory와의 인터뷰에 따르면 이들은 전문적인 질문이나 조언을 하지 못하며 단지 현재 상황을 빠르게 경찰 및 소방서로 전달하는 역할만 합니다.
  E-CallAssistant가 세계 각국의 긴급 상황실에 적용된다면 근무자는 신고자에게 적절한 조치를 하여 빠른 초기대응이 가능할 것입니다.
  ```

- Business model (새로운 내용으로 수정 필요, 좀 더 수정 필요)

  We will include E-Call Assistant in the software through our partnership with the companies that make each country's emergency systems. And we are currently meeting with DongSung company that organizes and manages integrated control center in Korea.

  E-Call Assistant can also be applied to various enterprise call centers. So, we made a partnership with Korean companies such as Dong-A Pharm, Masinda, and Airssakssak. And they are using E-Call Assistant to their contact services training section.

  ```
  E-CallAssistant 서비스의 주 이용 타겟은 긴급상황실 납품업체입니다.
  저희는 B2B 모델 방식으로 E-CallAssistant를 적용시킬 예정입니다.
  긴급신고 시스템을 제조하는 회사와의 파트너십을 통해 해당 소프트웨어에 저희의 제품을 포함시킬 것입니다.
  그리고 현재 국내 다수의 통합관제센터를 구축, 관리하는 동성이엔지엔디자인과 미팅 ~~.
  추가적으로 이러한 전화업무체계를 일반 콜센터에도 적용할 수 있다고 판단하여 동아제약과 여러번의 미팅을 진행했습니다.
  ```

- Expected Effect

  According to researchers at the University of Utah in the United States, **40% of the working productivity is lost** because the concentration is distracted and speed of work is decreased when workers do paper work and have a phone call at the same time. We make the workers **increase the empathy** to the caller and increase the efficiency of the task by letting them **focus on the phone calls**.

  In addition, even if a **special situation** such as terrorism or a dangerous article occurs, the control room worker will be able to take appropriate action according to the manual presented in the program. In an emergency situation, it will instantly present the manual to help you to **cope with the situation skillfully**.

  Emergency calls are the only escape and protection for victims. E-CALL will ensure that **accurate reports can be made, without missing any moment of the call**.

  ```
  미국 University of Utah 연구진에 따르면 전화 통화를 하면서 문서 작업을 하면 집중도와 업무속도가 떨어지기 때문에 생산성이 40%나 소실된다고 합니다.
  저희는 상황실 근무자가 전화통화에만 집중할 수 있게 하여 신고자에 대한 공감능력을 향상시키고, 업무 효율을 증대시킬 것입니다.
  또한, 테러 및 위험물 등의 특수한 상황이 발생하더라도 능숙한 상황조치를 도울 것입니다.

  긴급신고전화는 피해자에게 가장 유일한 탈출구이자 보호막입니다.
  E-CallAssistant는 신고자와의 통화내용을 단 한순간도 놓치지 않고 정확한 신고가 이뤄질 수 있도록 할 것입니다.
  ```

  ​