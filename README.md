# Julia Nova — Historical Fashion Designer / Photographer Website Archive

Historical responsive portfolio website for **Julia Nova**, presented in the site metadata as a fashion designer / stylist and photographer based in Chelyabinsk, Russia.

The repository preserves two Adobe Muse-era site iterations with separate desktop, tablet, and phone exports, bilingual / Russian content, photography / fashion portfolio sections, embedded audio-player code, analytics counters, and static SEO / sitemap files.

This is a **static website archive**, not a modern application codebase.

## Historical positioning

The Russian page metadata describes Julia Nova as:

```text
Дизайнер одежды. Фотограф. Челябинск. Россия.
```

and includes older service copy around:

- custom clothing design / tailoring;
- fashion accessories;
- participation in fashion shows;
- rental of finished pieces;
- orders in Chelyabinsk and across Russia;
- TFP / commercial photography;
- love story, corporate, wedding, studio, product, and birthday photography.

These are historical website claims and should not be treated as current commercial services without verification.

## Repository structure

```text
julianova.ru/      earlier Adobe Muse site export
julianova2/        later / parallel Adobe Muse iteration
```

Both contain generated assets such as:

```text
index.html
css/
fonts/
images/
scripts/
phone/
tablet/
muse_manifest.xml
sitemap.xml
```

The second iteration also includes files such as:

```text
rus.html
works/
```

## Responsive architecture

The first site uses Adobe Muse redirects to route visitors to separate device-specific builds:

```text
desktop
  -> tablet/index.html
  -> phone/index.html
```

The later version similarly redirects mobile users and contains dedicated phone output.

This is an older pre-responsive-component approach where desktop, tablet, and phone layouts were exported as separate pages rather than one modern responsive DOM / CSS layout.

## Adobe Muse provenance

The committed HTML identifies Adobe Muse generation, including a generator version in the 2015 Muse line.

Typical runtime assets include:

- jQuery 1.8-era code;
- `museutils.js`;
- `museredirect.js`;
- Muse CSS / widget output;
- generated manifests;
- separate device layouts.

The repository therefore preserves **generated website output**, not hand-maintained modern frontend source.

## Audio player

The site contains a custom / embedded HTML5 audio-player presentation with controls for:

- play / pause;
- current time;
- duration;
- progress;
- volume.

The audio-player CSS / JavaScript is embedded directly into the generated page output.

Before republishing, verify rights for any audio files or music associated with the original portfolio.

## Analytics and tracking

Historical pages include old third-party analytics code such as:

```text
Yandex.Metrika
Rating@Mail.ru
```

Those scripts are archival and should not be automatically re-enabled in a modern deployment.

If the site is relaunched, remove obsolete counters and configure current analytics only with an appropriate privacy / consent model.

## Historical domain inconsistency

The repository and later pages use variants around:

```text
julianova.ru
```

while one older English page contains alternate / redirect links using:

```text
jilianova.ru
```

This may be an old domain spelling / typo / migration artifact.

Choose one verified canonical domain before republishing or using the project in current portfolio materials.

## SEO content is historical

The old Russian page contains a large keyword list focused on custom dresses, tailoring, photography, and regional search terms.

This reflects SEO practices of the period and should not be copied into a current site unchanged. Modern search positioning should use accurate page content, structured metadata, accessible headings, and real service information rather than legacy keyword stuffing.

## Running locally

The sites are static exports and can be served with a simple HTTP server.

For the first iteration:

```bash
cd julianova.ru
python -m http.server 8000
```

For the second:

```bash
cd julianova2
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

## Portfolio / authorship boundary

This repository demonstrates historical **website design / production / portfolio presentation work** around the Julia Nova personal brand.

It does not by itself establish ownership or authorship of:

- the fashion designs;
- photography shown in the portfolio;
- audio tracks;
- third-party Muse widgets;
- every asset embedded in the site.

For a current design portfolio, describe only verified responsibilities and preserve client / creator attribution where appropriate.

## Recommended modernization

If this case is still useful for a current portfolio, a better presentation would keep selected screenshots and concise context instead of reviving the old Muse site verbatim.

Useful materials:

```text
screens/
  desktop-home.png
  mobile-home.png
  selected-works.png
README.md
```

with a short explanation of:

- project context;
- design role;
- responsive approach at the time;
- visual direction;
- fashion / photography portfolio requirements;
- what was shipped.

## Current status

**Historical Adobe Muse personal-brand / portfolio website archive.** Two generated responsive-site iterations are preserved, including desktop / tablet / phone versions, Russian / English content, audio UI, analytics, and portfolio assets. It is not a current application stack.

## License

No repository-wide license is assumed by this README. Verify rights to photographs, fashion imagery, audio, fonts, Adobe Muse widgets, analytics scripts, and client / personal-brand assets before redistribution.