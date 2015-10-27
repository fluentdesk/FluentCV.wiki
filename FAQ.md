### How do I use FluentCV?

FluentCV is based on the idea of:

1. establishing a "single source of truth" for your resume and career data
2. in the form of a versionable (and therefore durable) JSON, XML, or YAML document and
3. generating concrete resumes in specific formats at will.

That said, the workflow looks like this:

1. Create a JSON (or YAML, or XML) version of your resume. Optionally and optimally, put it under version control.
2. Use FluentCV, and/or FluentCV Desktop, and/or any JSON Resume-compatible tool, to help you author, generate, and present specific versions of your resume as needed.
3. When you need to update something, update the versioned source format of your resume.
4. Generate targeted resumes in specific formats as needed.

### Why another resume-authoring tool?

From the dev blog:

> When I started work on FluentCMD I had just one goal: **build a simple, trustworthy, local-only resume authoring tool.** After years of cross-submitting resumes to social networking and employment websites, each seemingly hungrier for my data than the last, I found myself craving a tool that was *anti-social*; that didn't ask users to register, enroll, or upload their resume data; that didn't require an internet connection; that didn't have ambitions for the cloud. Not that those things are evil or bad, necessarily, but in the middle of hyper-connected job-hunting landscape of 2015, I found myself wanting a tool that focused on the *resume artifact itself*, and beyond that, on the *career* artifact. So it was that, one night in the summer of 2015, I knocked the dust off my editor and got to work on FluentCV.