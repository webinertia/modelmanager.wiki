**ExampleTableGateway.php**
```
<?php

declare(strict_types=1);

namespace User\Model;

use Application\Model\AbstractModel;
use Laminas\Db\ResultSet\ResultSet;
use Laminas\Db\TableGateway\Exception\RuntimeException;
use Laminas\Db\TableGateway\Feature\EventFeature;
use Laminas\Db\TableGateway\Feature\FeatureSet;
use Laminas\Db\TableGateway\Feature\GlobalAdapterFeature;
use Laminas\EventManager\AbstractListenerAggregate;
use Laminas\EventManager\EventManagerInterface;
use Webinertia\ModelManager\TableGateway\TableGateway;

final class UsersTableGateway extends TableGateway
{
    /**
     * Name of the database table
     *
     * @var string $table
     */
    public $table;
    /**
     * @param string $table (database table name)
     * @param AbstractModel $arrayObjectPrototype
     * @param bool $enableEvents
     * @return void
     * @throws RuntimeException
     */
    public function __construct(
        $table,
        ?EventManagerInterface $eventManagerInterface = null,
        ?ResultSet $resultSetPrototype = null,
        $enableEvents = false,
        ?AbstractListenerAggregate $listener = null
    ) {
        // Set the table name
        $this->table = $table;
        // Create a FeatureSet
        $this->featureSet = new FeatureSet();
        $this->featureSet->setTableGateway($this);
        // Add the desired features
        $this->featureSet->addFeature(new GlobalAdapterFeature());
        // if we have an instance of the events manager and events are enabled, add the event feature
        if ($enableEvents && $listener instanceof AbstractListenerAggregate) {
            $eventFeature = new EventFeature($eventManagerInterface);
            $eventManager = $eventFeature->getEventManager();
            $listener->attach($eventManager);
            $this->featureSet->addFeature($eventFeature);
        }
        $this->resultSetPrototype = $resultSetPrototype ?? new ResultSet();
        // inititalize this instance
        $this->initialize();
    }

    /**
     * @param ResultSet $resultSetPrototype
     */
    public function setResultSetPrototype($resultSetPrototype): void
    {
        $this->resultSetPrototype = $resultSetPrototype;
    }
}
```
**UsersFactory.php** (this is the factory class for the model,  which is the resultSet prototype)
```
<?php

declare(strict_types=1);

namespace User\Model\Factory;

use Laminas\Config\Config;
use Laminas\EventManager\EventManager;
use Laminas\Log\Logger;
use Laminas\ServiceManager\Factory\FactoryInterface;
use Psr\Container\ContainerExceptionInterface;
use Psr\Container\ContainerInterface;
use Psr\Container\NotFoundExceptionInterface;
use User\Listener\UserInterfaceCreationListener;
use User\Model\Users;
use User\Model\UsersTableGateway;

final class UsersFactory implements FactoryInterface
{
    /**
     * @param string $requestedName
     * @param null|mixed[] $options
     * @throws NotFoundExceptionInterface
     * @throws ContainerExceptionInterface
     */
    public function __invoke(ContainerInterface $container, $requestedName, ?array $options = null): Users
    {
        $config = new Config($container->get('Config'));
        return new Users(
            $config->db->users_table_name,
            $container->get(EventManager::class),
            $config->db,
            $container->get(Logger::class),
            true,
            UsersTableGateway::class,
            new UserInterfaceCreationListener()
        );
    }
}
```
** ExampleGatewayListener.php**
```
<?php

declare(strict_types=1);

namespace User\Listener;

use Laminas\Db\TableGateway\Feature\EventFeature;
use Laminas\Db\TableGateway\Feature\EventFeature\TableGatewayEvent;
use Laminas\EventManager\AbstractListenerAggregate;
use Laminas\EventManager\EventManagerInterface;
use User\Model\Roles;

final class UserInterfaceCreationListener extends AbstractListenerAggregate
{
    /** @var Roles $roles */
    public function __construct()
    {
        $this->roles = new Roles();
    }

    /** @param int $priority */
    public function attach(EventManagerInterface $events, $priority = 1): void
    {
        $this->listeners[] = $events->attach(EventFeature::EVENT_POST_SELECT, [$this, 'postSelect'], $priority);
    }

    public function postSelect(TableGatewayEvent $event): void
    {
        // $resultSet = $event->getParam('result_set');
    }
}
```