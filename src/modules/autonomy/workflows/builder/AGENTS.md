# Builder Workflow

- Universal repair checks protect target-task authority and independent critic
  review; the agent selects behavior-specific proof.
- Publication composes installed task validation with the selected scope's
  `workflow.validationCommand` from trusted configuration. Configure the command
  in `.kota/config.json` using argv, for example `["python3", "-m", "pytest"]`.
  Missing configuration requires setup.
- Builder never chooses another task.
