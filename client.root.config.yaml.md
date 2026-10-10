```
version:
  name: velociraptor
  version: 0.75.6
  commit: 0e657d636
  build_time: "2025-12-29T14:15:51Z"
  compiler: go1.25.0
  system: linux
  architecture: amd64
Client:
  server_urls:
  - https://10.2.10.138:8000/
  ca_certificate: |
    -----BEGIN CERTIFICATE-----
    MIIDTDCCAjSgAwIBAgIRAJi6d/8deMQGKpGmcOZ94+0wDQYJKoZIhvcNAQELBQAw
    GjEYMBYGA1UEChMPVmVsb2NpcmFwdG9yIENBMB4XDTI2MTAxMDE5MzMzMloXDTM2
    MTAwNzE5MzMzMlowGjEYMBYGA1UEChMPVmVsb2NpcmFwdG9yIENBMIIBIjANBgkq
    hkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAumxvCnxyEtGakUzbIvDRbtqXYp4IEghw
    lcOZR/Qd4/1ghakSt2fxGtvpwypvAmHfiXTPp/GLy1Lm2RpHUHwmFY+qKSmEb2b/
    4UJo5P/5zVXuY9nY1OBP/JMzmYztfYbqDEkhR2lhHYq5xFzrt54J/PILAZI/AZjg
    2fQx+CfEZMc0q5bAJrl9BEQTaRNpyl7+vAYIQhLcSBevsqbZWRcn4ny2d9KY8xPn
    Tqcg3QJ2h0H0FI1Bl32nbq4gq8pMuZC8jh/hM2tGiU0PS/T8HXWnVOdi4b7jhW1g
    IxqIVYJm4pF7160qcoX7Jhqsrz3CHVjkngAOVTIaxMy3hMJde1r2CQIDAQABo4GM
    MIGJMA4GA1UdDwEB/wQEAwICpDAdBgNVHSUEFjAUBggrBgEFBQcDAQYIKwYBBQUH
    AwIwDwYDVR0TAQH/BAUwAwEB/zAdBgNVHQ4EFgQUTo3n/6FS191MTd4Z8vxKXSLA
    wtAwKAYDVR0RBCEwH4IdVmVsb2NpcmFwdG9yX2NhLnZlbG9jaWRleC5jb20wDQYJ
    KoZIhvcNAQELBQADggEBAI9FPi/wVOvXA3styN8/xKZ89o1DG6ip+GoA5wTgDIb5
    WpdQTfLitKQurufSgKvoRYb5ybdbu4b1gJ7cvbdqZlS5CdLmChvMIEZjlHHMpWdd
    UVgdGox1V4t5ym2QWxFk0EZreI9XWMnXbaAevTTD1U9pVZeLL35QKa9nYFllxo5i
    OxTsH8xU1NHd93EKkgQS1iBoPr+lrVnMuacHfT7HieJfys6gEgMnWbGxlmi++QCi
    kTg2IAJtEweA9UL0VqYNzcVDFUGd4bxdJCK/jz5sGF8GtoYZziosFFNgeZaY/YxI
    nEpcM2YLjtvzqWjNAsAF2VLxJjJHuJd5vfQugBYRhC4=
    -----END CERTIFICATE-----
  nonce: TVtYzkaaSms=
  writeback_darwin: /etc/velociraptor.writeback.yaml
  writeback_linux: /etc/velociraptor.writeback.yaml
  writeback_windows: $ProgramFiles\Velociraptor\velociraptor.writeback.yaml
  level2_writeback_suffix: .bak
  tempdir_windows: $ProgramFiles\Velociraptor\Tools
  max_poll: 60
  nanny_max_connection_delay: 600
  windows_installer:
    service_name: Velociraptor
    install_path: $ProgramFiles\Velociraptor\Velociraptor.exe
    service_description: Velociraptor service
  darwin_installer:
    service_name: com.velocidex.velociraptor
    install_path: /usr/local/bin/velociraptor
  version:
    name: velociraptor
    version: 0.75.6
    commit: 0e657d636
    build_time: "2025-12-29T14:15:51Z"
    compiler: go1.25.0
    system: linux
    architecture: amd64
  server_version:
    version: 0.75.6
    commit: 0e657d636
    build_time: "2025-12-29T14:15:51Z"
  use_self_signed_ssl: true
  max_upload_size: 5242880
  local_buffer:
    memory_size: 52428800
    disk_size: 1073741824
    filename_linux: /var/tmp/Velociraptor_Buffer.bin
    filename_windows: $TEMP/Velociraptor_Buffer.bin
    filename_darwin: /var/tmp/Velociraptor_Buffer.bin

```