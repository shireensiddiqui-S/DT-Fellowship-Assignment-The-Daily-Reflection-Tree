```mermaid
flowchart TD
    START([START - Good evening...]) --> A0_OPEN

    A0_OPEN{{"A0_OPEN - One word for today?
Productive / Tough / Mixed / Draining / Surprising"}}
    A0_OPEN --> A0_D1{A0_D1 - Decision}

    A0_D1 -->|Productive or Surprising| A1_Q_AGENCY_HIGH
    A0_D1 -->|Tough or Draining or Mixed| A1_Q_AGENCY_LOW

    subgraph AXIS1 ["AXIS 1 - Locus: Victim vs Victor"]
        A1_Q_AGENCY_HIGH{{"A1_Q_AGENCY_HIGH
When something went your way - what made it happen?"}}
        A1_Q_AGENCY_LOW{{"A1_Q_AGENCY_LOW
When things got hard - what was your first instinct?"}}

        A1_Q_AGENCY_HIGH --> A1_D2_HIGH{A1_D2_HIGH - Decision}
        A1_Q_AGENCY_LOW  --> A1_D2_LOW{A1_D2_LOW - Decision}

        A1_D2_HIGH -->|signal = internal| A1_Q_CHOICE_INT
        A1_D2_HIGH -->|signal = external| A1_Q_CHOICE_EXT
        A1_D2_LOW  -->|signal = internal| A1_Q_CHOICE_INT
        A1_D2_LOW  -->|signal = external| A1_Q_CHOICE_EXT

        A1_Q_CHOICE_INT{{"A1_Q_CHOICE_INT
A moment things were not going to plan - what did you do?"}}
        A1_Q_CHOICE_EXT{{"A1_Q_CHOICE_EXT
Somewhere in today there was a call - what was it closest to?"}}

        A1_Q_CHOICE_INT --> A1_D3{A1_D3 - Decision}
        A1_Q_CHOICE_EXT --> A1_D3B{A1_D3B - Decision}

        A1_D3  -->|axis1 dominant = internal| A1_R_INT
        A1_D3  -->|axis1 dominant = external| A1_R_EXT
        A1_D3B -->|axis1 dominant = internal| A1_R_INT
        A1_D3B -->|axis1 dominant = external| A1_R_EXT

        A1_R_INT[/"REFLECTION - Internal
You stayed in the driver seat today..."/]
        A1_R_EXT[/"REFLECTION - External
Hard days pull attention outward..."/]
    end

    A1_R_INT --> BRIDGE_1_2
    A1_R_EXT --> BRIDGE_1_2B

    BRIDGE_1_2[/"BRIDGE 1 to 2
Now let us shift to what you gave"/]
    BRIDGE_1_2B[/"BRIDGE 1 to 2
Now let us shift to what you put into it"/]

    BRIDGE_1_2  --> A2_OPEN
    BRIDGE_1_2B --> A2_OPEN

    subgraph AXIS2 ["AXIS 2 - Orientation: Entitlement vs Contribution"]
        A2_OPEN{{"A2_OPEN
Think about one interaction today.
Helped? Unnoticed? Extra effort? Frustrated?"}}
        A2_OPEN --> A2_D1{A2_D1 - Decision}

        A2_D1 -->|signal = contribution| A2_Q_CONTRIB
        A2_D1 -->|signal = entitlement| A2_Q_ENTITLE

        A2_Q_CONTRIB{{"A2_Q_CONTRIB
When you helped today - what was your honest motivation?"}}
        A2_Q_ENTITLE{{"A2_Q_ENTITLE
When you felt the gap between gave and got - what is under that?"}}

        A2_Q_CONTRIB --> A2_D2_C{A2_D2_C - Decision}
        A2_Q_ENTITLE --> A2_D2_E{A2_D2_E - Decision}

        A2_D2_C -->|axis2 dominant = contribution| A2_R_CONTRIB
        A2_D2_C -->|axis2 dominant = entitlement| A2_R_MIXED
        A2_D2_E -->|axis2 dominant = contribution| A2_R_MIXED
        A2_D2_E -->|axis2 dominant = entitlement| A2_R_ENTITLE

        A2_R_CONTRIB[/"REFLECTION - Contribution
You gave today without holding the ledger open"/]
        A2_R_MIXED[/"REFLECTION - Mixed
Today had both real giving and quiet scorekeeping"/]
        A2_R_ENTITLE[/"REFLECTION - Entitlement
A lot of today friction may be coming from a gap..."/]
    end

    A2_R_CONTRIB --> BRIDGE_2_3
    A2_R_MIXED   --> BRIDGE_2_3B
    A2_R_ENTITLE --> BRIDGE_2_3C

    BRIDGE_2_3[/"BRIDGE 2 to 3
Let us zoom out beyond tasks to see who else was in frame"/]
    BRIDGE_2_3B[/"BRIDGE 2 to 3
Who were you giving for?"/]
    BRIDGE_2_3C[/"BRIDGE 2 to 3
Who else showed up in your thinking today?"/]

    BRIDGE_2_3  --> A3_OPEN
    BRIDGE_2_3B --> A3_OPEN
    BRIDGE_2_3C --> A3_OPEN

    subgraph AXIS3 ["AXIS 3 - Radius: Self-Centric vs Altrocentric"]
        A3_OPEN{{"A3_OPEN
Today most significant moment - who came to mind?
Just me? Team? A person? Our purpose?"}}
        A3_OPEN --> A3_D1{A3_D1 - Decision}

        A3_D1 -->|signal = selfcentric| A3_Q_SELF
        A3_D1 -->|signal = altrocentric| A3_Q_OTHER

        A3_Q_SELF{{"A3_Q_SELF
When your focus was mostly on your own situation - was that?"}}
        A3_Q_OTHER{{"A3_Q_OTHER
When you think about the person in your mind - what was your relationship?"}}

        A3_Q_SELF  --> A3_D2_S{A3_D2_S - Decision}
        A3_Q_OTHER --> A3_D2_O{A3_D2_O - Decision}

        A3_D2_S -->|axis3 dominant = selfcentric| A3_R_SELF
        A3_D2_S -->|axis3 dominant = altrocentric| A3_R_WIDE
        A3_D2_O -->|axis3 dominant = selfcentric| A3_R_SELF
        A3_D2_O -->|axis3 dominant = altrocentric| A3_R_WIDE

        A3_R_SELF[/"REFLECTION - Self-Centric
A lot of today lived inside your own frame..."/]
        A3_R_WIDE[/"REFLECTION - Altrocentric
You moved beyond your own frame today..."/]
    end

    A3_R_SELF --> SUMMARY
    A3_R_WIDE --> SUMMARY

    SUMMARY[["SUMMARY
On agency: axis1 dominant summary
On contribution: axis2 dominant summary
On perspective: axis3 dominant summary"]]

    SUMMARY --> END([END - Get some rest. See you tomorrow.])

    classDef startEnd fill:#1a1a2e,stroke:#e94560,color:#fff
    classDef question fill:#16213e,stroke:#0f3460,color:#e0e0e0
    classDef decision fill:#0f3460,stroke:#533483,color:#fff
    classDef reflection fill:#533483,stroke:#e94560,color:#fff
    classDef bridge fill:#1a1a1a,stroke:#533483,color:#aaa
    classDef summary fill:#e94560,stroke:#fff,color:#fff

    class START,END startEnd
    class A0_OPEN,A1_Q_AGENCY_HIGH,A1_Q_AGENCY_LOW,A1_Q_CHOICE_INT,A1_Q_CHOICE_EXT,A2_OPEN,A2_Q_CONTRIB,A2_Q_ENTITLE,A3_OPEN,A3_Q_SELF,A3_Q_OTHER question
    class A0_D1,A1_D2_HIGH,A1_D2_LOW,A1_D3,A1_D3B,A2_D1,A2_D2_C,A2_D2_E,A3_D1,A3_D2_S,A3_D2_O decision
    class A1_R_INT,A1_R_EXT,A2_R_CONTRIB,A2_R_MIXED,A2_R_ENTITLE,A3_R_SELF,A3_R_WIDE reflection
    class BRIDGE_1_2,BRIDGE_1_2B,BRIDGE_2_3,BRIDGE_2_3B,BRIDGE_2_3C bridge
    class SUMMARY summary
```
