---
# Leave the homepage title empty to use the site title
title: 'CODEX-b'
summary: ''
date: 2026-01-05
type: landing

sections:
  # Developer Hero - Gradient background with name, role, social, and CTAs
  - block: dev-hero
    id: hero
    content:
      #username: me
      #greeting: "Looking into the Hidden Universe"
      show_status: true
      show_scroll_indicator: false
      typewriter:
        enable: true
        prefix: "Searching for"
        strings:
          - "the Hidden Universe"
          - "New Physics"
          - "Long-lived Particles"
        type_speed: 70
        delete_speed: 40
        pause_time: 2500
      cta_buttons:
        - text: Explore Codex-b
          url: "#about"
          icon: arrow-down
        # - text: Join Our Team
        #   url: "#contact"
        #   icon: envelope
    design:
      background:
        image: 
          filename: "me.jpg"
        color:
          light: "#fafafa"
          dark: "#0a0a0f"
      spacing:
        padding: ["0.1rem", "0", "4rem", "0"]
  
  # Filterable Portfolio - Alpine.js powered project filtering
  - block: portfolio
    id: about
    content:
      title: "Learn more about CODEX-b"
      #subtitle: "subtext"
      count: 0
      filters:
        folders:
          - about
      # buttons:
      #   - name: All
      #     tag: '*'
      #   - name: Full-Stack
      #     tag: Full-Stack
      #   - name: Frontend
      #     tag: Frontend
      #   - name: Backend
      #     tag: Backend
      default_button_index: 0
      # Archive link auto-shown if more projects exist than 'count' above
      # archive:
      #   enable: false  # Set to false to explicitly hide
      #   text: "Browse All"  # Customize text
      #   link: "/work/"  # Custom URL
    design:
      columns: 3
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]
  
 
  # Experience Timeline
  - block: resume-experience
    id: timeline
    content:
      title: "Timeline"
      date_format: Jan 2006
      items:
        - title: CODEX-b Proposed
          company: Tech Corp
          company_url: ''
          company_logo: ''
          location: San Francisco, CA
          date_start: '2023-01-01'
          date_end: ''
          description: |2-
            * Lead development of microservices architecture serving 1M+ users
            * Improved API response time by 40% through optimization
            * Mentored team of 5 junior developers
            * Tech stack: React, Node.js, PostgreSQL, AWS
        - title: Full-Stack Developer
          company: Startup Inc
          company_url: ''
          company_logo: ''
          location: Remote
          date_start: '2021-06-01'
          date_end: '2022-12-31'
          description: |2-
            * Built and deployed 3 production applications from scratch
            * Implemented CI/CD pipeline reducing deployment time by 60%
            * Collaborated with design team on UI/UX improvements
            * Tech stack: Next.js, Express, MongoDB, Docker
        - title: Junior Developer
          company: Web Agency
          company_url: ''
          company_logo: ''
          location: New York, NY
          date_start: '2020-01-01'
          date_end: '2021-05-31'
          description: |2-
            * Developed client websites using modern web technologies
            * Maintained and updated legacy codebases
            * Participated in code reviews and agile ceremonies
            * Tech stack: React, WordPress, PHP, MySQL
    design:
      columns: '1'
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]



  # Gallery
  - block: markdown
    id: gallery
    content:
      title: "Gallery"
      text: |
        <div class="not-prose gallery-grid">
          <img src="/gallery/image1.jpg" alt="CODEX-b gallery image 1">
          <img src="/gallery/image2.jpg" alt="CODEX-b gallery image 2">
          <img src="/gallery/image3.jpg" alt="CODEX-b gallery image 3">
          <img src="/gallery/image4.jpg" alt="CODEX-b gallery image 4">
          <img src="/gallery/image5.jpg" alt="CODEX-b gallery image 5">
          <img src="/gallery/image6.jpg" alt="CODEX-b gallery image 6">
        </div>

        <style>
          .gallery-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 20px;
            width: 1200px;
            max-width: 95vw;
            position: relative;
            left: 50%;
            transform: translateX(-50%);
          }

          .gallery-grid img {
            width: 100%;
            aspect-ratio: 16 / 9;
            object-fit: contain;
            background: #08080c;
            border-radius: 10px;
            display: block;
            margin: 0;
          }

          @media (max-width: 640px) {
            .gallery-grid {
              grid-template-columns: 1fr;
            }
          }
        </style>

    design:
      background:
        color:
          light: "#f5f5f5"
          dark: "#08080c"

      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  #Who We Are

  - block: markdown
    id: whoweare
    content:
      title: Participating Institutions
      subtitle: ""
      text: |

       <img
           src="/whoweare/inst_logos.jpg"
           alt="CODEX-b Participating Institutions"
           style="display: block; width: 100%; max-width: 1000px; height: auto; margin: 0 auto;">
          </div>        

    design:
      columns: '1'
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]


  # Recent Blog Posts
  - block: collection
    id: news
    content:
      title: News
      subtitle: ''
      text: ''
      filters:
        folders:
          - news
        exclude_featured: false
      count: 3
      order: desc
    design:
      view: article-grid
      columns: 3
      background:
        color:
          light: "#f5f5f5"
          dark: "#08080c"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]
  
  # Contact Section
  - block: contact-info
    id: contact
    content:
      title: Contribute
      subtitle: ""
      email: codex-b-for-outreach@cern.ch
      autolink: true
      text: |
    design:
      columns: '1'
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]
   
---
