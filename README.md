# PHPMD Analysis Action

GitHub Action to run PHP Mess Detector (PHPMD).

## Usage

```yaml
- uses: zeroseven/action-phpmd@v1
  with:
    config: '.phpmd.xml'
    paths: 'src/'
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `php-version` | PHP version | No | `8.3` |
| `config` | Path to .phpmd.xml | **Yes** | - |
| `paths` | Paths to analyze | No | `.` |
| `format` | Output format | No | `github` |
| `exclude` | Exclude patterns | No | `` |

## License

MIT
