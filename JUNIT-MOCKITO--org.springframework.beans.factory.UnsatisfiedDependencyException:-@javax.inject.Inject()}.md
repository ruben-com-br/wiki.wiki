Caused by: org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name  Unsatisfied dependency expressed through field ; nested exception is org.springframework.beans.factory.NoSuchBeanDefinitionException: No qualifying bean of type available: expected at least 1 bean which qualifies as autowire candidate. Dependency annotations: {@javax.inject.Inject()}

RESOLVI TROCANDO 

@ExtendWith(SpringExtension.class)
POR 
@ExtendWith(MockitoExtension.class)