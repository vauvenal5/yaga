---
title: 'FAQ'
linkTitle: 'FAQ'
description: 'Answers to common questions about using Yaga and its development.'
weight: 30
---
## Topic: App behavior

### Some of my images are missing a blur hash. What can I do?
This is most likely because the metadata for the respective images are not available. Consult the Nextcloud documentation, a fix which worked on my server:
```bash
occ files:scan --path="/USER_ID/files/Photos" --generate-metadata
```

### Some of my images are not previewed correctly. What can I do?
If you are using **Consistant Photo Shapes** previews, and some pictures are displayed correctly while others are not, it is again a metadata issue. You can try to fix it by running the following command on your Nextcloud server:
```bash
occ files:scan --path="/USER_ID/files/Photos" --generate-metadata
```

## Topic: Development

### Why is this repository mostly empty?
Most of the work is being done in the [Nextcloud Neon fork](https://github.com/vauvenal5/neon) since it will be upstreamed. If you want to check out current development have a look at the [yaga-tag](https://github.com/vauvenal5/neon/tree/yaga) of my fork.

### Locking for the old Yaga app?
The repository was renamed to [Yaga-0.x](https://github.com/vauvenal5/yaga-0.x) and will not be maintained anymore.
