# gesta-iac-gcp

Google Cloud for [gesta](https://gesta-rs.github.io/gesta/)'s infrastructure as code: `GcpKms` seals a
stage's state under a Cloud KMS key, so CI opens it with a short-lived identity and no stored key.

```toml
[dependencies]
gesta-iac-gcp = "0.2"
```

| `gesta-iac-gcp` | `gesta-iac` |
|---|---|
| 0.2 | 0.4 |
| 0.1 | 0.3 |

## Seal a stage with a Cloud KMS key

```rust
use gesta_iac::StageId;
use gesta_iac::seal::KeyWrapper;
use gesta_iac_gcp::GcpKms;

fn keys(_stage: &StageId) -> Vec<Box<dyn KeyWrapper>> {
    let ring = "projects/acme/locations/europe-west1/keyRings/gesta";
    vec![GcpKms::new(format!("{ring}/cryptoKeys/state")).into()]
}

let stage = StageId::new("shop", "prod").unwrap();
assert_eq!(
    keys(&stage)[0].describe(),
    "Google Cloud KMS key projects/acme/locations/europe-west1/keyRings/gesta/cryptoKeys/state"
);
```

Give the function to your runner: `Runner::new("shop").key_wrappers(keys)`. The key's purpose must be
`ENCRYPT_DECRYPT`. Name the key and not one of its versions: Google picks the version.

[Key services](https://gesta-rs.github.io/gesta/infrastructure/key-services/) says how to seal a
stage with it, and why to keep a key of your own beside it.

## Permissions

| To | The run needs, on the key |
|---|---|
| Open a stage | `roles/cloudkms.cryptoKeyDecrypter` |
| Seal one, `state rekey`, or rotate | `roles/cloudkms.cryptoKeyEncrypterDecrypter` |

## Credentials

Each variable is looked up in the run's
[secret sources](https://gesta-rs.github.io/gesta/infrastructure/secrets/), the environment first. The
first that is set is used:

| Credentials | From |
|---|---|
| An access token | `GOOGLE_OAUTH_ACCESS_TOKEN`: what `gcloud auth print-access-token` prints |
| A credentials file | `GOOGLE_APPLICATION_CREDENTIALS`: the path of a file that `gcloud auth application-default login` or `google-github-actions/auth` wrote |

A service account's key file is refused. Use workload identity federation, or impersonate the
account. No metadata server is asked.

### In GitHub Actions

Give the job `id-token: write` and run `google-github-actions/auth` first. It writes the file and sets
`GOOGLE_APPLICATION_CREDENTIALS`, so the repository stores no secret:

```yaml
permissions:
  contents: read
  id-token: write
steps:
  - uses: actions/checkout@v4
  - uses: google-github-actions/auth@v2
    with:
      workload_identity_provider: projects/123456789/locations/global/workloadIdentityPools/ci/providers/github
      service_account: shop-deploy@acme.iam.gserviceaccount.com
  - run: cargo run -p shop-infra -- deploy --stage prod --yes
```

Limit the provider to the repository and the branch.

## Tests

`cargo test` runs against a fake Google Cloud on localhost. `tests/live.rs` runs against Google Cloud
itself. It is opt-in, and its first lines say what it needs.

## Licence

MIT or Apache-2.0, at your option.
