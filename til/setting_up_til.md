# Learning how to get it set up

It took some doing, but I was able to get my TIL set up. I used Simon Willison's TIL as inspiration. It took a bit of doing as it wasn't just a 'copy and paste' sort of thing.

The `til` needs the following files:

```
├── .github
│   └── workflows
│       └── [build.yml](https://github.com/ryancheley/til/blob/main/.github/workflows/build.yml)
├── LICENSE
├── README.md
├── [build_database.py](https://github.com/simonw/til/blob/main/build_database.py)
├── [generate_screenshots.py](https://github.com/simonw/til/blob/main/generate_screenshots.py)
├── pyproject.toml
├── templates
│   ├── [index.html](https://github.com/simonw/til/blob/main/templates/index.html)
│   ├── [row.html](https://github.com/simonw/til/blob/main/templates/row.html)
│   └── [til_base.html](https://github.com/simonw/til/blob/main/templates/til_base.html)
├── [update_readme.py](https://github.com/simonw/til/blob/main/update_readme.py)
└── uv.lock
```

You will need to change the following files to use your GitHub TIL instead of Simon's

* .github/workflows/build.yml
* README.md
* build_database.py

Some caveats:

* I removed the `soundness check`, the `Setup Node.js` and the `Deploy Datasette using Vercel` steps as they didn't apply to my situation.

Once you have all of that you should be able to successfully build a TIL a la Simon Willison.
