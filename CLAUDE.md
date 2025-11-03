## CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

베이스 이력서, 경력기술서를 수정하고 경력 사항을 마크다운 파일로 관리해서 추후 활용도를 높이기 위해서 사용합니다.

## 저장소 구조

```
/
├── seowoo/            # 개인 경력 데이터 (진실의 근원)
│   ├── career_history/    # 경력 및 프로젝트
│   │   └── index.md     # 경력 개요
│   ├── skills/           # 기술 및 소프트 스킬
│   ├── goals/           # 커리어 목표
│   └── personal_projects/ # 개인 프로젝트
└── claude/            # AI 어시스턴트 작업공간
    ├── instructions/     # 이력서 작성 가이드라인
    ├── job_descriptions/ # 타겟 채용공고
    ├── preparation/    # 프로젝트나 경험별 예상질문 등
    ├── resume-files/   # 이력서 파일 모음(완성본)
    └── resumes/         # 생성된 직무별 이력서
```

## 핵심 아키텍처 원칙

### 데이터 플로우

1. **소스 데이터**: 모든 사실 정보는 `seowoo/` 디렉토리에 마크다운 파일로 저장
2. **AI 지침**: `claude/instructions/`에 이력서 생성 가이드라인 포함
3. **출력**: 직무 요구사항에 따라 `claude/resumes/`에 맞춤형 이력서 생성

### 이력서 생성 워크플로우

- **입력**: 채용공고를 `claude/job_descriptions/`에 배치
- **처리**: AI 어시스턴트가 `claude/instructions/editing.md` 가이드라인 준수
- **검증**: 품질 보증을 위해 `claude/instructions/checklist.md` 사용
- **출력**: 직무별 이력서를 `{직무명}.md`로 `claude/resumes/`에 저장

## 중요한 가이드라인

### 데이터 무결성

- `seowoo/` 디렉토리에 없는 사실을 **절대로** 생성하거나 추론하지 않음
- 모든 이력서 내용은 경력 히스토리의 소스 파일에서 추적 가능해야 함
- 구조화된 경력 데이터의 사실 정보만 사용

### 이력서 맞춤화

- 제공된 채용공고를 사용하여 특정 직무 요구사항에 맞게 이력서 조정
- 각 타겟 포지션에 대해 관련 경험과 스킬 강조
- 검증을 위해 `claude/instructions/checklist.md`의 체크리스트 준수

### 콘텐츠 구성

- 프로젝트 세부사항은 career_history 하위 디렉토리의 별도 파일에 저장
- 기본 이력서 템플릿은 `claude/resumes/base_resume.md`에 위치
