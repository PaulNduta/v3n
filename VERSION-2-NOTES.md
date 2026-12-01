# v3n Portfolio — Version 2 implementation notes

## Direction

- Professional identity: ICT Support & Cybersecurity.
- Design: retain the dark terminal aesthetic with more polished spacing, navigation, cards and responsive behaviour.
- Primary work: DVWA/XAMPP security lab, Equipment Checkout App, networking and surveillance experience, Elastic Security exploration and Wazuh deployment challenges.

## Implemented

- Updated site metadata, author bio and navigation.
- Reworked the homepage introduction and featured work cards.
- Expanded the About and CV pages using the information present in the supplied portfolio and established conversation context.
- Added a Jekyll `projects` collection and six individual project/experience pages.
- Replaced the introductory post's placeholder and clarified its professional narrative.
- Reworked the writeup landing page and reusable writeup template.
- Added responsive and keyboard-focus styling for interactive project cards.
- Configured the `/v3n` GitHub Pages project-site base path and made internal links baseurl-aware.
- Removed the non-existent CV PDF download link; the CV page now offers an email request until a real PDF is added.
- Removed the decorative claim that the site owner is "online".

## Intentionally not invented

- No employment dates were added because none were present in the supplied source.
- No LinkedIn URL was added because one was not supplied.
- No individual project repository URLs were invented.
- Elastic Security is labelled as exploration, not a completed deployment.
- Wazuh is documented as an unsuccessful local deployment attempt due to resource constraints.
- Project pages identify where screenshots, code, test evidence or implementation details still need to be added.

## Validation

- YAML configuration and page front matter parsed successfully.
- Project-card links were checked against the project collection files.
- Placeholder strings and the missing CV PDF reference were checked and removed.
- A full Jekyll build was not run in the preparation environment because Bundler/Jekyll dependencies were not installed. Run `bundle install` and `bundle exec jekyll build` before publishing.
