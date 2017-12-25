# [Docker를 사용해 SyntaxNet 쉽게 실행하기](http://www.whycouch.com/2016/07/how-to-install-and-use-syntaxnet-and.html)

깃헙에서 설치하라는 것들이 많고 귀찮아서, 미리 만들어놓은 Docker image를 사용해 쉽게 SyntaxNet과 Parsey McParseface를 사용하는 방법을 알려줬음

## [먼저 Docker를 설치한다](https://docs.docker.com/)

<img src="http://cfile24.uf.tistory.com/image/991C1B4F5A4099923693BD" width="50%">

설치하고 실행 중인 것을 확인

## 터미널 실행

	$ docker version
    
이라고 쳐서 설치가 제대로 됐는지 확인한다.

## Docker image 사용

	$ docker pull brianlow/syntaxnet-docker
    
[brianlow의 docker image 사용](https://github.com/brianlow/syntaxnet-docker)

다운받는데 시간이 좀 걸릴 수 있음 1기가 정도되는 크기의 image이기 때문에

## SyntaxNet 사용

	$ docker run --name mcparseface --rm -i -t brianlow/syntaxnet-docker bash
    
다운받은 SyntaxNet image를 실행시키고, 영어로 원하는 문장을 넣어줌
    
	$ echo "I was at the liquor store, and Jack had a shotgun pointed to the owner." \
    | syntaxnet/demo.sh

아래와 같이 출력이 되는 것을 확인할 수 있음

Input : 
	
    I was at the liquor store , and Jack had a shotgun pointed to the owner.
    
Output : 

	was VBD ROOT
	+-- I PRP nsubj
	+-- at IN prep
	|   +-- store NN pobj
	|       +-- the DT det
	|       +-- liquor NN nn
	+-- , , punct
	+-- and CC cc
	+-- had VBD conj
	|   +-- Jack NNP nsubj
	|   +-- pointed VBN ccomp
	|       +-- shotgun NN nsubj
	|       |   +-- a DT det
	|       +-- to IN prep
	|           +-- owner NN pobj
	|               +-- the DT det
	+-- . . punct

## SyntaxNet 결과

	1.	CC Coordinating conjunction
	2.	CD Cardinal number
	3.	DT Determiner
	4.	EX Existential there
	5.	FW Foreign word
	6.	IN Preposition or subordinating conjunction
	7.	JJ Adjective
	8.	JJR Adjective, comparative
	9.	JJS Adjective, superlative
	10.	LS List item marker
	11.	MD Modal
	12.	NN Noun, singular or mass
	13.	NNS Noun, plural
	14.	NNP Proper noun, singular
	15.	NNPS Proper noun, plural
	16.	PDT Predeterminer
	17.	POS Possessive ending
	18.	PRP Personal pronoun
	19.	PRP$ Possessive pronoun
	20.	RB Adverb
	21.	RBR Adverb, comparative
	22.	RBS Adverb, superlative
	23.	RP Particle
	24.	SYM Symbol
	25.	TO to
	26.	UH Interjection
	27.	VB Verb, base form
	28.	VBD Verb, past tense
	29.	VBG Verb, gerund or present participle
	30.	VBN Verb, past participle
	31.	VBP Verb, non-3rd person singular present
	32.	VBZ Verb, 3rd person singular present
	33.	WDT Wh-determiner
	34.	WP Wh-pronoun
	35.	WP$ Possessive wh-pronoun
	36.	WRB Wh-adverb

## [Docker란 무엇인가?](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)

## [SyntaxNet이란](https://research.googleblog.com/2016/05/announcing-syntaxnet-worlds-most.html)

## [SyntaxNet이란 번역](https://cpuu.postype.com/post/166917/)
