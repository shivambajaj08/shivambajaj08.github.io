---
permalink: /
title: ""
author_profile: true
redirect_from: 
- /about/
- /about.html
---

Hello! I am an Assistant Professor in the Department of Aerospace Engineering at Embry-Riddle Aeronautical University at Daytona Beach. I am broadly interested in developing principled frameworks for complex large-scale systems (systems with high degree of freedom or many decision makers) which are robust to real-world disturbances and adversarial attacks. My frameworks provide modeling, design, and analysis tools while enabling such systems to operate capably and safely. While I enjoy establishing theoretical properties of my frameworks, I also strongly believe in demonstrating their validity on real hardware platforms. My approach combines techniques from control theory, game theory, and reinforcement learning to address the fundamental challenges of scalability, uncertainty, and complexity in such systems.

$${\color{red}Note}:$$
I am actively looking for motivated students interested in solving problems in the area of control, optimization, machine learning, and multi-agent systems. Students who have a strong mathematical background in linear algebra and probability are encouraged to apply. If you fit this description, please feel free to email me with your CV.

Previously,  I was a postdoctoral scholar in the School of Electrical and Computer Engineering at Purdue University from September 2023 to August 2026, where I worked with Professor Vijay Gupta. I received my Ph.D. in 2023 from the department of Electrical and Computer Engineering at Michigan State University where I was advised by Professor Shaunak D. Bopardikar.

<style>
  .news-timeline {
    position: relative;
    margin: 1.25rem 0 2rem 0.5rem;
    padding-left: 2rem;
    border-left: 2px solid #cbd5e1;
  }
  .news-timeline .timeline-item {
    position: relative;
  }
  .news-timeline .timeline-item:last-child {
    margin-bottom: 0 !important;
  }
  .news-timeline .timeline-dot {
    position: absolute;
    left: -2.38rem;
    top: 0.35rem;
    width: 11px;
    height: 11px;
    border-radius: 50%;
    background-color: #2563eb;
  }
  .news-timeline .timeline-date {
    font-size: 0.85rem;
    font-weight: 700;
    color: #2563eb;
    letter-spacing: 0.02em;
    margin-bottom: 0.15rem;
  }
  .news-timeline .timeline-content {
    font-size: 0.96rem;
    line-height: 1.45;
  }
  .news-timeline .timeline-content a {
    text-decoration: none;
  }
  .news-timeline .timeline-content a:hover {
    text-decoration: underline;
  }
</style>

## Recent news

{% capture news_raw %}
2026-10-20|10/20/2026|Our paper titled, "Leveraging Offline Data for Online Linear Quadratic Control" has been accepted for publication by IEEE Transactions on Automatic Control (IEEE-TAC)
~~~
2026-10-13|10/13/2026|Our paper titled, "Personalized and Collaborative Online LQR via Thompson Sampling" has been accepted for publication at Neurips 2026
~~~
2025-09-23|09/23/2025|Gave a talk (Invited) titled, "Towards Designing Robust Smart Infrastructure Systems" at IEEE CSS Rising Star Symposium. Online available at: <a href="https://www.youtube.com/watch?v=Ifu6g-tkVEU">https://www.youtube.com/watch?v=Ifu6g-tkVEU</a>.
~~~
2025-08-06|08/06/2025|Attended an invited workshop for Future Faculty Fellows organized by Northeastern Univeristy
~~~
2025-06-08|06/08/2025|Gave a talk titled, "Robust Modeling for Complex Large-Scale Systems" at University of Maryland, College park
~~~
2025-04-11|04/11/2025|Our paper titled, "Competitive Perimeter Defense in Linear Environments" has been accepted for publication by Theoretical Computer Science
~~~
2025-04-08|04/08/2025|Our paper titled, "Time-Optimal Trajectory of a Dubins Vehicle with a Controllable Laser" has been accepted for publication by IEEE Transactions on Automatic Control (IEEE-TAC)
~~~
2025-04-01|04/01/2025|Presented a poster at the 2025 CERIAS Annual Cybersecurity Symposium at Purdue University
~~~
2024-10-20|10/20/2024|Our paper titled, "Rationality of Learning Algorithms in Normal-Form Games" has been accepted for publication by IEEE Control Systems Letters (IEEE-LCSS)
~~~
2024-05-30|05/30/2024|Our paper titled, "Randomized Competitive Perimeter Defense on a Line" has been accepted for publication by IEEE Control Systems Letters (IEEE-LCSS)
~~~
2024-05-30|05/30/2024|Presented a poster at the 2024 CERIAS Annual Security Symposium at Purdue University
~~~
2024-04-27|04/27/2024|Presented a poster at the 10th Midwest Workshop on Control and Game Theory
~~~
2024-01-09|01/09/2024|Our Paper titled, "Multi-vehicle perimeter defense in conical environments" has been accepted for publication by IEEE Transactions on Robotics (IEEE-TRO)
~~~
2023-07-20|07/20/2023|Successfully passed my PhD defense
~~~
2023-05-31|05/31/2023|Our Paper titled, "Perimeter defense using a turret with finite range and startup time" has been accepted for publication in the American Control Conference (ACC)
~~~
2023-04-22|04/22/2023|Presented a poster at the 9th Midwest Workshop on Control and Game Theory
~~~
2022-08-15|08/15/2022|Awarded a certificate in Leadership, Team Work and Communication
~~~
2022-04-14|04/14/2022|Received the best poster award at Michigan State University Engineering Graduate Symposium
~~~
2022-03-31|03/31/2022|Graduated from Michigan State University Leadership Academy Cohort
~~~
2019-07-31|07/31/2019|Graduated from Michigan State University with M.Sc. in Electrical and Computer Science
{% endcapture %}

{% assign news_items = news_raw | strip | split: "~~~" %}

<div class="news-timeline">
  {% for item in news_items %}
    {% assign clean_item = item | strip %}
    {% if clean_item != "" %}
      {% assign fields = clean_item | split: "|" %}
      {% assign curr_date = fields[0] | strip %}
      {% assign display_date = fields[1] | strip %}
      {% assign news_text = fields[2] | strip %}

      {% assign next_index = forloop.index0 | plus: 1 %}
      {% assign next_raw = news_items[next_index] | strip %}

      {% if next_raw and next_raw != "" %}
        {% assign next_fields = next_raw | split: "|" %}
        {% assign next_date = next_fields[0] | strip %}

        {% assign curr_year = curr_date | date: "%Y" | plus: 0 %}
        {% assign curr_month = curr_date | date: "%m" | plus: 0 %}
        {% assign next_year = next_date | date: "%Y" | plus: 0 %}
        {% assign next_month = next_date | date: "%m" | plus: 0 %}

        {% assign month_diff = curr_year | minus: next_year | times: 12 | plus: curr_month | minus: next_month %}
        {% assign gap_px = month_diff | times: 14 | plus: 24 %}

        {% if gap_px < 24 %}
          {% assign gap_px = 24 %}
        {% elsif gap_px > 110 %}
          {% assign gap_px = 110 %}
        {% endif %}
      {% else %}
        {% assign gap_px = 0 %}
      {% endif %}

      <div class="timeline-item" style="margin-bottom: {{ gap_px }}px;">
        <span class="timeline-dot" title="{{ display_date }}"></span>
        <div class="timeline-date">{{ display_date }}</div>
        <div class="timeline-content">{{ news_text }}</div>
      </div>
    {% endif %}
  {% endfor %}
</div>
