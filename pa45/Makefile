include ../scripts/student-assignment.mk

PA45_WORK ?= $(ROOT)/obj/pa45
PA45_OPT_LEVEL ?= 3
RUSTGM_TEST_JOBS ?= 2
ifdef PA45_ARTIFACT
PA45_ARTIFACT_ARG := --artifact $(PA45_ARTIFACT)
else
PA45_ARTIFACT_ARG :=
endif

test: test-hosted
.PHONY: test-hosted test-self-hosting
ifeq ($(origin RUSTGM_TEST_APP),file)
test-hosted: all
endif
test-hosted:
	$(PYTHON) "$(ROOT)/scripts/storage.py" run --prune-under obj/pa45-hosted -- $(PYTHON) "$(ROOT)/scripts/check_hosted_fixture.py" --assignment pa45 --app "$(abspath $(RUSTGM_TEST_APP))" --out "$(or $(RUSTGM_CHECK_OUT),$(ROOT)/obj/pa45-hosted/$$(date +%s%N))"
test-self-hosting:
	$(PYTHON) "$(ROOT)/scripts/pa37_self_host.py" --work "$(PA45_WORK)" --optimization "$(PA45_OPT_LEVEL)" --jobs "$(RUSTGM_TEST_JOBS)" $(PA45_ARTIFACT_ARG) $(PA45_ARGS) complete --build-stage0
