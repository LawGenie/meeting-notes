### product_registration_requirement_workflowflow.png

``` mermaid
---
config:
  layout: fixed
---
flowchart TB
 subgraph subGraph0["LangGraph Workflow"]
        N1["Node 1<br>키워드 추출<br>OpenAI/HF/Heuristic"]
        UnifiedWorkflow["Unified Workflow<br>LangGraph StateGraph"]
        N2["Node 2<br>기관별 문서 검색<br>타겟 기관 매핑<br>Tavily Search"]
        N3["Node 3<br>하이브리드 API<br>Backend API + 웹 검색"]
        N4["Node 4<br>웹 스크래핑<br>9개 기관 처리"]
        N5["Node 5<br>결과 통합"]
  end
 subgraph subGraph1["결과 통합 및 검증 Node 5"]
        GetPrecedents["FAISS DB 판례 조회<br>"]
        DirectSearch["HS 코드 직접 검색<br>10개 판례"]
        SimilarSearch["의미론적 유사 검색<br>5개 판례"]
        MergePrecedents["판례 병합<br>중복 제거"]
        Phase1["Phase 1<br>세부 규정 분석<br>병렬 실행"]
        Phase2["Phase 2<br>검사 절차 분석<br>병렬 실행"]
        Phase3["Phase 3<br>처벌 벌금 분석<br>병렬 실행"]
        Phase4["Phase 4<br>유효기간 분석<br>병렬 실행"]
        CrossValidation["교차 검증<br>규정 충돌 감지"]
        PrecedentValidation["🆕 판례 기반 검증<br>LLM 요구사항 추출<br>일치도 비교"]
        ExtractReqs["판례 요구사항 추출<br>GPT-4o-mini"]
        CompareReqs["우리 vs 판례 비교<br>유사도 계산"]
        CalcScore["검증 점수 계산<br>0.85 = 85% 일치"]
        GenFlags["Red Flags 생성<br>누락/추가 요구사항"]
        MakeVerdict["판정: RELIABLE/<br>NEEDS_REVIEW/<br>UNRELIABLE"]
        CalcConfidence["🎯 통합 신뢰도 계산<br>판례 40% + 교차 30% + 출처 30%"]
        FinalScore{"통합 점수<br>0.87"}
        LLMSummary["LLM 요약 생성<br>GPT-4o-mini<br>15개 섹션"]
  end
 subgraph subGraph2["DB 저장"]
        SaveRequirements["requirements_analysis_cache<br>HS코드 + 상품명"]
        SaveDB["DB 저장<br>ProductAnalysisCache"]
        SavePrecedents["precedents 데이터"]
        SaveValidation["precedent_validation 결과"]
        SaveConfidence["overall_confidence"]
        SaveSummary["verification_summary"]
  end
 subgraph subGraph3["Frontend 표시"]
        UI1["1.핵심 조치사항"]
        Frontend["Frontend 렌더링<br>15개 섹션 표시"]
        UI2["2.필수 문서 목록"]
        UI3["3.준수 단계"]
        UI4["4.위험 요소"]
        UI5["5.예상 비용"]
        UI6["6-12.기타 섹션"]
        UI7["13.🧪 검사 절차 비용"]
        UI8["14.⚖️ 처벌 벌금"]
        UI9["15.⏰ 유효기간 갱신"]
        UI10["🆕 판례 검증 결과"]
        UI11["🆕 통합 신뢰도<br>RELIABLE/NEEDS_REVIEW"]
  end
    Start(["상품 등록"]) --> CheckHS{"HS 코드<br>있는가?"}
    CheckHS -- 없음 --> End1["요건 분석 스킵"]
    CheckHS -- 있음 --> CheckCache1{"현재 상품<br>캐시 존재?<br>7일 이내"}
    CheckCache1 -- 있음 --> UseCache1["기존 캐시 사용<br>분석 실행 안 함"]
    CheckCache1 -- 없음 --> CheckCache2{"같은 HS 코드<br>다른 상품 캐시<br>존재? 7일 이내"}
    CheckCache2 -- 있음 --> CopyCache["✅ 캐시 복사<br>새 상품에 저장<br>0.1초"]
    CheckCache2 -- 없음 --> StartAnalysis["🚀 AI 분석 시작<br>Backend → AI Engine"]
    CopyCache --> LogCopy["로그: 캐시 복사 완료"]
    LogCopy --> End2["완료"]
    StartAnalysis --> UnifiedWorkflow
    UnifiedWorkflow --> N1
    N1 --> N2
    N2 --> N3
    N3 --> N4
    N4 --> N5
    N5 --> GetPrecedents
    GetPrecedents --> DirectSearch & SimilarSearch
    DirectSearch --> MergePrecedents
    SimilarSearch --> MergePrecedents
    MergePrecedents --> Phase1 & Phase2 & Phase3 & Phase4
    Phase1 --> CrossValidation
    Phase2 --> CrossValidation
    Phase3 --> CrossValidation
    Phase4 --> CrossValidation
    CrossValidation --> PrecedentValidation
    PrecedentValidation --> ExtractReqs
    ExtractReqs --> CompareReqs
    CompareReqs --> CalcScore
    CalcScore --> GenFlags
    GenFlags --> MakeVerdict
    MakeVerdict --> CalcConfidence
    CalcConfidence --> FinalScore
    FinalScore --> LLMSummary
    LLMSummary --> N6["Node 6<br>최종 결과 정리"]
    N6 --> SaveDB
    SaveDB --> SaveRequirements & SavePrecedents & SaveValidation & SaveConfidence & SaveSummary
    SaveSummary --> ReturnToBackend["Backend API 응답 반환"]
    ReturnToBackend --> BackendDTO["DTO 변환<br>RequirementAnalysisResponse"]
    BackendDTO --> Frontend
    Frontend --> UI1 & UI2 & UI3 & UI4 & UI5 & UI6 & UI7 & UI8 & UI9 & UI10 & UI11
    UseCache1 --> End2
    End1 --> End2
    UI11 --> End3(["완료"])
     N1:::aiStyle
     UnifiedWorkflow:::aiStyle
     N2:::aiStyle
     N3:::aiStyle
     N4:::aiStyle
     N5:::aiStyle
     GetPrecedents:::precedentStyle
     MergePrecedents:::precedentStyle
     PrecedentValidation:::precedentStyle
     UseCache1:::cacheStyle
     CopyCache:::cacheStyle
     StartAnalysis:::aiStyle
     N6:::aiStyle
    classDef cacheStyle fill:#e1ffe1,stroke:#00cc66,stroke-width:3px
    classDef aiStyle fill:#ffe1e1,stroke:#ff0000,stroke-width:2px
    classDef precedentStyle fill:#f0e1ff,stroke:#9900ff,stroke-width:2px
    style GetPrecedents fill:#f0e1ff
    style PrecedentValidation fill:#ffe1f0
    style CalcConfidence fill:#e1ffe1
    style Frontend fill:#e1f5ff
    style Start fill:#e1f5ff
    style CheckCache2 fill:#fff4e1
    style CopyCache fill:#e1ffe1
    style StartAnalysis fill:#ffe1e1
    style End3 fill:#e1ffe1

```

### system_architecture.png


``` mermaid
---
config:
  theme: mc
  layout: fixed
---
flowchart TB
 subgraph subGraph0["Frontend Layer"]
        A["React SPA<br>포트 3000"]
        B["AI Chatbot<br>다국어 지원"]
        C["Dashboard<br>사용자별 맞춤"]
  end
 subgraph subGraph1["API Gateway"]
        D["Spring Boot API<br>포트 8080"]
        E["사용자 인증"]
        F["비즈니스 로직"]
        G["캐시 관리"]
  end
 subgraph subGraph2["AI Engine"]
        H["FastAPI Service<br>포트 8000"]
        I["LangGraph Workflow"]
        J["LLM Models<br>GPT-4/Gemini"]
        K["RAG System"]
  end
 subgraph subGraph3["Data Layer"]
        L["PostgreSQL<br>메인 DB"]
        M["DB 캐시<br>7일 TTL"]
        N["FAISS<br>벡터 DB"]
  end
 subgraph subGraph4["External Services"]
        O["FDA API"]
        P["USDA API"]
        Q["EPA API"]
        R["CBP API"]
  end
    A --> D
    B --> D
    C --> D
    D --> H & L & M
    H --> I & K & N & O & P & Q & R
    I --> J
```


### workflow.png


``` mermaid
---
config:
  layout: fixed
---
flowchart LR
 subgraph subGraph0["Product Registration LangGraph Workflow"]
        HS_TAX_NODE["HS_CODE Recommendation<br>Tariff Calculation"]
        START1["START"]
        REQ_NODE["Requirements<br>Analysis Node"]
        PREC_NODE["Precedents<br>Analysis Node"]
        VERIFY_NODE["Verification<br>Node"]
        INTEGRATE["Integration<br>Node"]
        END1["END"]
  end
 subgraph subGraph1["HS Code Recommendation</br>Tariff Calculation LangGraph"]
        VECTOR["Vector Search<br>Node"]
        START2["START"]
        LLM["LLM Reasoning<br>Node"]
        FINALIZE["Finalize<br>Node"]
        END2["END"]
        VECTOR_DB[("HTS Data<br>Vector DB")]
        OPENAI_API["OpenAI API"]
  end
 subgraph subGraph2["Requirements Analysis LangGraph"]
        AGENCY["Agency Mapping<br>Node"]
        START3["START"]
        PARALLEL["Parallel Search<br>Node"]
        SUMMARY["LLM Summary<br>Node"]
        END3["END"]
        TAVILY_API["Tavily API"]
        GOV_API["Gov APIs"]
        OPENAI_API2["OpenAI API"]
  end
 subgraph subGraph3["Precedents Analysis LangGraph"]
        CACHE_CHECK["메모리 캐시 확인<br>(7일 TTL)"]
        TAVILY_SEARCH["Tavily API 호출<br>(cbp_scraper.py)"]
        AUTO_SAVE["벡터 DB 자동 저장"]
        FAISS_SEARCH["FAISS 유사 판례 검색<br>(vector_precedents_search.py)"]
        PAST_PRECEDENTS["과거 저장된 판례 활용"]
        DATA_MERGE["CBP 최신 + 벡터 DB<br>데이터 결합"]
        GPT_ANALYSIS@{ label: "<span style=\"background-color:\">Pattern Analysis</span><br>AI 분석" }
        RESULT_GEN["결과 생성<br>(성공/실패/인사이트)"]
        TAVILY_API3["Tavily API"]
        VECTOR_DB3[("Precedents<br>Vector DB")]
        OPENAI_API3["OpenAI API<br>GPT-4o-mini"]
  end
    START1 --> HS_TAX_NODE
    HS_TAX_NODE --> REQ_NODE
    REQ_NODE --> PREC_NODE
    PREC_NODE --> VERIFY_NODE
    VERIFY_NODE --> INTEGRATE
    INTEGRATE --> END1
    START2 --> VECTOR
    VECTOR --> LLM
    LLM --> FINALIZE
    FINALIZE --> END2
    VECTOR -.-> VECTOR_DB
    LLM -. "GPT-4o" .-> OPENAI_API
    START3 --> AGENCY
    AGENCY --> PARALLEL
    PARALLEL --> SUMMARY
    SUMMARY --> END3
    PARALLEL -. Tavily .-> TAVILY_API
    PARALLEL -. "Data.go.kr" .-> GOV_API
    SUMMARY -. "GPT-4o" .-> OPENAI_API2
    HS_TAX_NODE ==> START2
    REQ_NODE ==> START3
    PREC_NODE ==> CACHE_CHECK
    CACHE_CHECK -- Hit --> RESULT_GEN
    CACHE_CHECK -- Miss --> TAVILY_SEARCH
    TAVILY_SEARCH --> AUTO_SAVE & DATA_MERGE
    AUTO_SAVE --> FAISS_SEARCH
    FAISS_SEARCH --> PAST_PRECEDENTS
    PAST_PRECEDENTS --> DATA_MERGE
    DATA_MERGE --> GPT_ANALYSIS
    GPT_ANALYSIS --> RESULT_GEN
    TAVILY_SEARCH -. CBP Search .-> TAVILY_API3
    FAISS_SEARCH -. Similarity .-> VECTOR_DB3
    GPT_ANALYSIS -. "<span style=background-color:>GPT-4o</span><br style=--tw-scale-x:>" .-> OPENAI_API3
    GPT_ANALYSIS@{ shape: rect}
    style HS_TAX_NODE fill:#2196F3
    style START1 fill:#4CAF50
    style REQ_NODE fill:#FF9800
    style PREC_NODE fill:#E91E63
    style END1 fill:#4CAF50
    style VECTOR fill:#9C27B0
    style LLM fill:#9C27B0
    style FINALIZE fill:#9C27B0
    style CACHE_CHECK fill:#F44336
    style TAVILY_SEARCH fill:#FBC02D
    style AUTO_SAVE fill:#4CAF50
    style FAISS_SEARCH fill:#00BCD4
    style DATA_MERGE fill:#FF9800
    style GPT_ANALYSIS fill:#9C27B0

```


